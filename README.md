# Harbor

Move or copy photos, videos and Live Photos from an iPhone to a Windows PC, sorted into dated folders.

## [Download for Windows](https://github.com/celalcelikkaya/harbor-releases/releases/latest)

Windows 10 or 11 (64 bit). Plug in your iPhone with a USB cable, unlock it and tap **Trust**.

![Harbor reading an iPhone](media/harbor-scanning.png)

## What it does

- Reads the iPhone over USB. No iTunes, no iCloud, no app on the phone.
- Shows how many photos you took each year. Pick a range by dragging across the bars.
- **Move** frees space on the iPhone: each file is removed from the phone only after it is safely on the PC.
  **Copy** leaves the phone untouched.
- Sorts everything into `YYYY\MM-Month\DD-MM-YYYY\` with `Images`, `Videos` and `Live Photos` folders.
  Screenshots and images saved from apps like WhatsApp get their own `Screenshots` and `Saved` folders.
- Waits when the cable comes out or the phone locks, then carries on where it stopped.
- Skips what is already on the PC, so running it again only brings the new photos.
- Keeps a plain log of every file it touched.
- Works offline. Nothing leaves your PC.

| Pick your years | Confirm |
| --- | --- |
| ![Year picker](media/harbor-pick.png) | ![Move confirmation](media/harbor-confirm.png) |
| **Transfer** | **Done** |
| ![Transfer in progress](media/harbor-transfer.png) | ![Finished transfer](media/harbor-done.png) |

## Installing

The installer is not code signed yet, so Windows SmartScreen may say it does not recognise the app.
Click **More info**, then **Run anyway**.

## About

Built with C# and WPF on .NET 8 by [Celal Çelikkaya](https://celalcelikkaya.github.io/#harbor).
This repository only hosts the installer; the source code is private.

## License

Copyright © 2026 Celal Çelikkaya. All rights reserved. Harbor is proprietary software: free to
download and use, but it may not be copied, modified, redistributed or sold without written permission.
See [LICENSE](LICENSE).
