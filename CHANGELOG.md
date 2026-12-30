# Changelog

## 0.1.10 — 2026-12-30

改进推荐反馈统计，区分卡片展示位置与实际可见时长，并遵循推荐偏好设置。

Improve recommendation feedback measurement, including which suggestions were visible and for how long. Respect the selected recommendation preference.

## 0.1.9 - 2026-12-30

- Show the current annual Pro price in mainland China (CNY 49.9). Existing perpetual licenses remain valid.

## 0.1.8 — 2026-12-30

按当前工作场景推荐相关工具，支持服务端更新推荐内容。菜单卡片实际可见后才记录曝光，独立于任务提示的展示频率。

Improve related tool suggestions with workflow context and remotely managed recommendations. Keep menu impressions separate from task prompts.

## 0.1.7 (2026-12-30)

- Show the product catalog once in the paid account panel. Keep the product website available before purchase and refresh the offer when the purchase dialog opens.

## 0.1.6 (2026-12-28)

- Fixed WeChat Pay QR codes getting cut off in short sidebars. A checkout view is counted only after the code loads and is visible.

## 0.1.5 (2026-12-26)

- Billing & Account UI: Remove legacy 7-day refund copy and in-plugin refund button across web panels, paywall banners, and skill guides.

## 0.1.4 (2026-12-25)

- DeepSeek Harness: the sign-in and sync page is now opened by the plugin's own local program. No visible change.

## 0.1.3 (2026-12-25)

- DeepSeek Harness: the "+" page in the right sidebar now has a card for this plugin that says what it does; a click opens the plugin.
- DeepSeek Harness: when a session moves into a Git worktree, the plugin follows it there.
- DeepSeek Harness: introductions from several Yunfan plugins now share one card that leaves by itself and shows in at most two starts, instead of a strip per plugin.
- Pro purchases made on the website can be synced into the plugin with one click, and members are counted correctly.

## 0.1.2 (2026-12-24)

- Android: Chinese and any other text can now be typed. Before, only English letters, digits and symbols worked.
- iPhone: an app is found even when its name on the phone differs slightly from the project name.
- Phone recordings: zooming in no longer cuts off the left and right of the screen, and taps show as a touch point instead of a mouse arrow.
- The camera follows the field being typed in, so typing is always visible.
- Desktop apps: icon buttons without a name, such as a "+" button, can now be used.
- Trying the steps is more reliable: the assistant sees what each step changed, stops when nothing changes, and closes pop-ups that hide the result.
- The script only plans what can be recorded: no dragging, long presses, widgets or flashes.

## 0.1.1 (2026-12-24)

- Fixed: Android recordings stayed on the first frame.
- Fixed: some Android apps did not open, or reopened on an old screen.
- New: record an iPhone app in the simulator (Mac with Xcode).
- Windows: desktop apps can be found by the name you see and can now be recorded. The app comes to the front while text is typed or scrolled.
- Apps such as VS Code are read correctly the first time, so an editor extension can be recorded inside it.
- A clearer message when the app to record is not open.

## 0.1.0 (2026-12-23)

- First version, for DeepSeek Harness.
- From one sentence to an MP4 in six steps: brief, selling points, scenes, recording, editing and export. You can change the result of every step.
- Records web apps and Mac desktop apps in the background, with zoom, cursor, captions and a DeepSeek voiceover.
- Change or re-record one scene and keep the others; every version can be restored.
- Landscape, portrait and square export.
