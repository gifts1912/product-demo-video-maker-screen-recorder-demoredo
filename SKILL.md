---
name: demoredo
description: Make a demo, promo or tutorial video of the user's own software (web app, desktop app, iPhone or Android app, or a Harness/editor plugin) with automatic screen recording, zoom, captions and voice-over. Use when the user asks for a demo video, product video, promo clip, screen recording of their app, tutorial video, or wants to redo one scene (演示视频、宣传视频、产品介绍视频、操作教程视频、录屏、自动录屏). Not for editing existing footage or generating video from text.
---

# DemoRedo

The user decides what to show; DemoRedo operates the app, records it and makes the MP4. Work happens in six steps in the DemoRedo panel, and the user confirms each one: brief, selling points, scenes, record, edit, export.

## What to do

1. Find out from the project how the app runs: the local address (web), the app name (desktop; iPhone app in a running simulator) or the package name (Android). Start the dev server if it is a web app that is not running yet.
2. Call `create_demo` with the app name, what the user wants to show in their own words, the target and the project folder. Choose `purpose` only if the user said it. Pass `reset` only when the project already has a command that restores demo data, and the user agrees.
3. Tell the user, in one or two sentences, to open the DemoRedo panel to confirm the selling points and scenes.
4. If the user names a selling point in chat, add it with `add_selling_point` after the brief step is confirmed. Check progress with `get_demo`.

## Rules

- Do not record, click through or edit the user's app yourself; the panel does this with the user watching.
- Remind the user to use demo data without keys, phone numbers or emails.
- Never type a password. If the app needs sign-in, the user signs in from the panel.
