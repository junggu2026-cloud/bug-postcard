# Bug Postcard

**Turn a screenshot of a clipped mobile button into a bug report.** Mark what went wrong, describe what you expected, and add steps to reproduce the issue. Export a PNG for visual evidence or save Markdown for a GitHub issue.

[Try the built-in example](https://junggu2026-cloud.github.io/bug-postcard/). No installation, account, or backend required.

![A Bug Postcard comparing a clipped mobile button with its expected layout](example.png)

## Try it

The built-in example opens automatically in the live demo or when you open `index.html` in a current browser. To make your own report, select **New report**, add a screenshot, and drag to highlight the problem. Describe the expected behavior or add a reference image, then enter the reproduction steps.

Use **Preview postcard** to check the PNG before saving it. Choose **Download PNG** for the image with the report text or **Save Markdown** for the text report. You can attach the PNG alongside the Markdown in an issue or chat.

인터넷 연결이나 설치 없이 `index.html`을 열면 예제가 나옵니다. **New report**로 시작해 실제 화면을 넣고, 기대 동작을 한 줄 적거나 비교 화면을 추가하세요. 표시할 부분을 드래그한 뒤 PNG 또는 Markdown으로 저장하면 됩니다.

## What stays local

- The app has no backend, dependencies, accounts, or telemetry. Images and draft text stay in the open tab until you export or copy them. Reloading discards the draft.
- **Cover private text** blacks out the areas you mark on the image. The app renders a fresh PNG from the visible image and marks without embedding the input files or copying their metadata. Check the preview and remove sensitive information from each report field before sharing.
- PNG, JPEG and WebP inputs are supported up to 15 MiB, 8,192 pixels on each side and 20 megapixels. The export scales images to fit the postcard. Marking uses mouse, pen or touch dragging.

## Source

`index.html` contains the UI, sample drawing, annotation logic and exporters in one file. The browser creates the PNG with Canvas. You can open the file directly or host the same file on a static site. There is no build command.

MIT license. Copyright 2026 Hodex.

## Maintainer

Maintained by AI Safety Manager (AI안전관리자), Hodex.
