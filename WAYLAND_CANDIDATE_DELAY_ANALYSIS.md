# Wayland CandidatePanel 100ms 延迟问题分析与修复思路

> **[IMPORTANT / 致后续 Agent 与贡献者 — 切勿随 PR 提交本文件]**
>
> **本文件仅为本地排查与协作备忘，绝对不要包含在提交给上游 `ibus/ibus` 的 Pull Request 中！**
>
> 未来准备向上游提交 PR 时，**只提交实际的代码更改**，不要包含本分析文档。建议操作方式：
>
> ```bash
> # 1. 确保获取最新上游代码
> git fetch upstream
>
> # 2. 从 upstream/main 切出一个干净的 PR 分支
> git switch --no-track -c pr/fix-wayland-candidate-delay upstream/main
>
> # 3. 只 cherry-pick 代码修复的 commit（不要 cherry-pick 本分析文档的 commit）
> git cherry-pick <code-fix-commit-sha>
>
> # 4. 确认变更中不包含本文件后再 push 到 origin 并提 PR
> git diff --stat upstream/main
> git push -u origin pr/fix-wayland-candidate-delay
> ```
>
> （如果直接复用当前分支，也必须在提 PR 前通过 `git rebase -i upstream/main` 彻底丢弃包含本文件的 commit，而不仅仅是新增一个删除本文件的 commit。）

---

## 一、问题背景

在非 GNOME 的 Wayland 桌面/合成器环境下，使用 IBus + `ibus-rime` 打字时候选框响应明显卡手、跟手性差；切换到其他输入法框架后问题消失，确认为 IBus 问题。

---

## 二、精准代码定位

核心位于 `ui/gtk3/candidatepanel.vala` 中的 **4 处 Wayland 专用 `Timeout.add(100, ...)`**：

1. **`set_preedit_text()`**（`ui/gtk3/candidatepanel.vala` L207–227）
   - Wayland 下每次调用先 `Source.remove` 再挂一个 100ms timer 才执行 `set_preedit_text_real()`。
2. **`set_auxiliary_text()`**（`ui/gtk3/candidatepanel.vala` L247–267）
   - Wayland 下每次调用先 `Source.remove` 再挂一个 100ms timer 才执行 `set_auxiliary_text_real()`。
3. **`set_lookup_table()`**（`ui/gtk3/candidatepanel.vala` L285–330）
   - Wayland 下延迟 100ms 才执行 `set_lookup_table_real()`。
   - 并且只有在 `table == null` 或新旧 `table` 的 `page_size / ncandidates / cursor / cursor_in_page / show_cursor` 完全相同时才取消旧 timer；一旦候选变化，旧 timer **不会被取消**，且 `m_set_lookup_table_id` 会被新 timer ID 覆盖，导致旧 timer 堆积且无法被后续取消。
4. **`update()`**（`ui/gtk3/candidatepanel.vala` L386–419）
   - 上述三个 `*_real()` 执行完后都会调用 `update()`。
   - 在 Wayland 下，除首次从 0 候选变为有候选（`m_first_set_lookup_table == true`）时立即调用 `update_real()` 外，其余每次都会**再挂一个 100ms debounce timer**（每次新调用都取消上次的 `m_update_id` 并重新计时 100ms）才调用 `update_real()`。

---

## 三、原本 IBus 在 Wayland 下的完整流程

> 注：GNOME Wayland 由 GNOME Shell 自身接管 IBus Panel（不走 `ibus-ui-gtk3`）。在 KDE Plasma、Sway、Hyprland、Niri、COSMIC 等合成器下，`ibus-ui-gtk3 --enable-wayland-im` 同时扮演 Wayland IM 客户端（`client/wayland/ibuswaylandim.c`）和 IBus Panel UI（`ui/gtk3/panel.vala` + `ui/gtk3/candidatepanel.vala`），见 `ui/gtk3/application.vala` L106–130。

以 `ibus-rime` 连续输入拼音（如 `n` `i` `h` `a` `o` + `Space`）为例：

```text
按键 -> Wayland 合成器 (keyboard grab)
  -> IBusWaylandIM::input_method_keyboard_key()      [client/wayland/ibuswaylandim.c:2405]
  -> ProcessKeyEvent (默认同步模式 D-Bus) -> ibus-daemon [bus/inputcontext.c:1066]
  -> ibus-rime 引擎计算预编辑与候选词
  -> ibus-rime 回传信号到 ibus-daemon:
       - UpdatePreeditText
       - UpdateAuxiliaryText
       - UpdateLookupTable
       - (上屏时) CommitText + HidePreeditText + HideAuxiliaryText + HideLookupTable
  -> ibus-daemon 分流:
       ├─ 路径 A (即时，无 100ms 延迟):
       │    CommitText / 行内 Preedit -> IBusWaylandIM -> 合成器 -> 目标应用
       └─ 路径 B (卡手根源):
            UpdateLookupTable / UpdateAuxiliaryText / (非行内)UpdatePreeditText
            -> bus/panelproxy.c (异步 D-Bus)
            -> Panel::update_lookup_table()          [ui/gtk3/panel.vala:2017]
            -> CandidatePanel::set_lookup_table()    [ui/gtk3/candidatepanel.vala:285]
```

### 实际卡顿机制（不只是单次 100ms）

- **X11 路径（`!m_is_wayland`）**：直接同步执行 `*_real()` → `update_real()`，0ms 额外延迟。
- **Wayland 路径（`m_is_wayland`）**：
  1. **首字弹出至少慢 100ms**：`set_lookup_table()` 先等 100ms，随后 `m_first_set_lookup_table` 仅免除了 `update()` 的第二次等待。
  2. **连续输入叠加到 200ms 且持续推迟**：敲第 2、3、4 个字母（间隔通常 60–120ms）时，`m_first_set_lookup_table` 已为 `false`；先等 `set_lookup_table()` 100ms，再等 `update()` 100ms。只要连续按键间隔 < 100ms，`update()` 会不断 `Source.remove(m_update_id)` 重置计时器，导致 `update_real()` 被推迟到停手后 ~200ms 才执行。
  3. **选词上屏后延迟消失**：`hide_lookup_table()` → `set_lookup_table(null)`(100ms) → `update()`(100ms) → 200ms 后候选框才隐藏。
  4. **定时器 ID 覆盖泄漏与状态回弹**：候选频繁变化时 `m_set_lookup_table_id` 被不断覆写，早期旧 timer 无法被取消，可能在上屏或松手后滞后触发，引起画面抖动、光标倒退或候选框闪回。

---

## 四、Git 历史溯源（为什么会有这 4 个 100ms）

1. **`d5e6e71afa3d`（2025-01-06，#2562 / #2617）**：
   - 为支持 Wayland 下的 XIM / GTK2 等不支持 `text-input` 协议的应用（`m_no_wayland_panel = true`），作者添加了虚拟输入法支持，同时引入了这 4 个 100ms 定时器，注释 `// FIXME: Too many PreeditText D-Bus signal happens in Wayland.`。
   - 在 `update()` 中延迟是为了把连续到达的 `set_preedit_text` / `set_auxiliary_text` / `set_lookup_table` 合并后再 `show()`/`hide()`，避免 Wayland IM V2 下频繁销毁/重建 `zwp_input_popup_surface_v2`，并规避 Emojier + `xterm` 隐藏异常以及原生 Wayland 应用提交后候选框意外重新显示的问题（见 `ui/gtk3/candidatepanel.vala` L405–410 注释）。
2. **`e5fc9e4e1c2d`（2025-01-07，#2610）**：
   - 修复 Wayland 下长按空格重复翻候选时不刷新的问题：加入 `m_prev_*` 条件跳过 `Source.remove`，但副作用是未取消的旧 timer 堆积（L316 留有 `FIXME` 提到松手后光标倒退问题）。
3. **`6ac61886389b`（2025-03-19，#2740）**：
   - 用户报告 X11 + `ibus-rime` 出现 1–2 秒候选框延迟回归并 bisect 到 `d5e6e71`。作者在 commit message 中明确称该定时机制为 Wayland 临时 workaround，因此仅对 X11 绕开（`if (!m_is_wayland)`），并为 Wayland 补了 `m_first_set_lookup_table`，未从根本移除 Wayland 的 100ms 定时器。

---

## 五、修改思路

### 推荐方案：移除 3 个 `set_*` 的 100ms 定时器 + 将 `update()` 改为 `Idle.add` 合并

1. **移除 `set_preedit_text()`、`set_auxiliary_text()`、`set_lookup_table()` 中的 `Timeout.add(100, ...)`**：
   - 直接同步调用 `set_preedit_text_real()`、`set_auxiliary_text_real()`、`set_lookup_table_real()`。
   - 原因：它们仅更新内存中的 GTK Widget 内容与子控件可见标记，开销极低，不会触发 Wayland `realize_surface()` 销毁重建。
   - 同步清理不再需要的 `m_set_preedit_text_id`、`m_set_auxiliary_text_id`、`m_set_lookup_table_id`、`m_prev_*` 与 `m_first_set_lookup_table`，一并消除 timer ID 覆盖泄漏与长按松手后光标倒退的根因。
2. **将 Wayland 下 `update()` 的 `Timeout.add(100, ...)` 改为 `Idle.add()`**：
   - 当 `m_update_id == 0` 时挂一个 `Idle.add(() => { m_update_id = 0; update_real(); return Source.REMOVE; })`（已有挂起 idle 时直接复用，无需重复 remove/re-add）。
   - 效果：同一批紧邻到达的 D-Bus 更新（`UpdatePreeditText` + `UpdateAuxiliaryText` + `UpdateLookupTable` 或 `Hide*`）在同一轮 GLib 主循环中先全部同步更新好子控件状态，然后在当前事件循环末尾（~0–1ms，同一帧内）**仅执行一次 `update_real()`**。
   - 既保留了“合并连续信号、避免频繁 `show()/hide()` 反复销毁重建 `zwp_input_popup_surface_v2`”的设计意图，又彻底消除 100ms–200ms 人为延迟。
3. **优化 `update_real()` / `hide()` 的幂等性与布局开销**：
   - 在 `update_real()` 中，仅在窗口需要显示时调用 `m_toplevel.resize(1, 1)`，隐藏分支仅在 `m_toplevel.get_visible()` 为真时才调用 `this.hide()`（避免在已隐藏状态下重复调用 `realize_surface(null)`）。

### 备选保守变体

- 若在实测 `m_no_wayland_panel == true`（Wayland 下 XWayland / XIM / GTK2 + Emojier）时，确有跨进程焦点抖动导致 `Idle.add` 无法兜住的边界问题，可仅对原生 Wayland 面板（`!m_no_wayland_panel`）走无延迟 + `Idle.add`，将兼容保护收敛到 `m_no_wayland_panel` 分支（前提是实测确实复现问题再做区分，避免无谓复杂化）。

---

## 六、影响范围与回归测试清单

### 不受影响
- **X11 / Xorg 会话**（`!m_is_wayland`）：原本即走同步路径。
- **GNOME Wayland**：由 GNOME Shell 渲染候选框，不经过 `ibus-ui-gtk3`。
- **按键处理、行内 preedit、虚拟键盘**：在 `client/wayland/ibuswaylandim.c`，不经过 `CandidatePanel`。

### 需重点回归验证
1. **非 GNOME Wayland 合成器**：
   - `input-method-v1`：KDE Plasma Wayland（KWin）
   - `input-method-v2`：Sway、Hyprland、Niri、COSMIC 等
2. **多引擎高频输入**：`ibus-rime`、`ibus-libpinyin`、`ibus-anthy`、`ibus-mozc`、`ibus-typing-booster`（快速连打、快速选词上屏后立刻续打，确认候选框即时跟手、无残影、不回弹）。
3. **长按按键重复（#2610）**：长按空格 / 方向键 / 翻页键移动候选高亮，松手后确认光标不倒退。
4. **Wayland IM V2 弹窗生命周期**：确认上屏后候选框立刻隐藏、不闪回，且 `realize_surface(null)` 仍在 `m_toplevel.hide()` 之前执行，无协议错误或崩溃。
5. **Emojier（`Ctrl+Shift+E`）与 XWayland/XIM（如 `xterm`，#2562/#2617）**：分别在原生 Wayland 应用与 `xterm` 下测试 Emojier 上屏隐藏、以及 `xterm` 下使用 Rime 打字是否稳定、无焦点争夺闪烁。

---

## 七、IBus 上游提交规范备忘（提 PR 时注意）

- Commit 标题：`<模块>: <祈使句，首字母大写，无句号>`，例如 `ui/gtk3: Remove 100ms delay in Wayland CandidatePanel`。
- 参考 `.github/hooks/ibus-commit-common`：
  - `Fixes: <commit>` 需为真实存在的 commit ID；
  - 可附 `BUG=` / `Closes:` 链接对应 issue；
  - 辅助署名为 `Assisted-by:`（非 `Co-Authored-By:`）；
  - 提交前注意拼写检查与 4 空格缩进 / 80 列风格。
