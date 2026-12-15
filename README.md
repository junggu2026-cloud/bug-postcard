# Bug Postcard

**Show exactly what broke.** Turn a screenshot into a visual bug report you can hand to a teammate, paste into a GitHub issue, or attach to an AI chat.

![A Bug Postcard comparing a clipped mobile button with its expected layout](example.png)

## Try it

Open `index.html` in a current browser. A sample report opens immediately. For your own report, choose **New report** and add the actual screenshot. Enter the expected behavior or add a reference image. Drag to highlight the relevant area. Add reproduction steps and download the PNG. The PNG contains the report text, and the Markdown file is available for issue trackers and chat.

인터넷 연결이나 설치 없이 `index.html`을 열면 예제가 나옵니다. **New report**로 시작해 실제 화면을 넣고, 기대 동작을 한 줄 적거나 비교 화면을 추가하세요. 표시할 부분을 드래그한 뒤 PNG 또는 Markdown으로 저장하면 됩니다.

## What stays local

- The app has no backend, dependencies, accounts, or telemetry. Images and draft text stay in the open tab until you export or copy them. Reloading discards the draft.
- **Cover private text** draws solid black rectangles. The app renders a fresh PNG from the visible image and marks without embedding the input files or copying their metadata. Check the preview and remove sensitive text from the report fields before sharing it.
- PNG, JPEG and WebP inputs are supported up to 15 MiB, 8,192 pixels on each side and 20 megapixels. The export scales images to fit the postcard. Marking uses mouse, pen or touch dragging.

## Source

`index.html` contains the UI, sample drawing, annotation logic and exporters in one file. The browser creates the PNG with Canvas. You can open the file directly or host the same file on a static site. There is no build command.

MIT license. Copyright 2026 Hodex.

## Maintainer

Maintained by AI Safety Manager (AI안전관리자), Hodex.
