<h1 align="center">Auto Flow: AI Video &amp; Image Automation Tool</h1>

<p align="center"><b>Batch AI images and videos on Google Flow - paste a prompt list, press Start, and every result lands on your computer.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/auto-flow-prompt-automati/lhcmnhdbddgagibbbgppakocflbnknoa"><img alt="Get it on the Chrome Web Store" src="https://img.shields.io/badge/Chrome%20Web%20Store-Add%20to%20Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://duckspace.net/en/auto-flow/"><img alt="Website" src="https://img.shields.io/badge/Website-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/auto-flow/"><img alt="Auto Flow: AI Video &amp; Image Automation Tool for Google Flow" src="docs/screenshots/en/cover.webp" width="860"></a></p>

Chrome extension that automates Google Flow: batch-generate Veo 3.1 and Omni Flash videos and Nano Banana images from a prompt list, with queue and auto-download.

**Full guide, screenshots and videos: [duckspace.net/en/auto-flow](https://duckspace.net/en/auto-flow/)**

---

## Get started

1. **Install &amp; open the panel** - Add Auto Flow from the Chrome Web Store and click its toolbar icon (or the floating button on the Flow page) - it opens its own control window.
2. **Sign in** - Sign in with Google to load your plan, and sign in to Google Flow with your own account on the flow.google.com tab - the extension picks up the session and shows your credits.
3. **Paste prompts &amp; press Start** - Paste prompts or import a .txt, choose the model and aspect ratio, click Add to queue, then Start. Results go to Downloads, task by task.

[Get it on the Chrome Web Store](https://chromewebstore.google.com/detail/auto-flow-prompt-automati/lhcmnhdbddgagibbbgppakocflbnknoa) · [Watch the video tutorial](https://www.youtube.com/watch?v=bypemVBVOHo)

---

## Features

Two generators - Flow Image and Flow Video - each with its own work table and queue, sharing one image library and one character library.

### Flow Image - batch images

Paste prompts or import a .txt, one prompt per line or split on blank lines for multi-line prompts. Pick a Nano Banana model (2 Lite, 2.1, Pro), 5 aspect ratios, concurrent rows and the wait between rows. The work table shows references, results and generation time; click a result to view it large or open its folder.

<img alt="Auto Flow: Flow Image - batch images" src="docs/screenshots/en/flow-image.webp" width="760">

### Quality, references &amp; watermark removal

Tick 1K, 2K and 4K to download exactly the resolutions you need. Up to 4 images per prompt and 10 reference images per row; Use for all or Sequential mode (each row uses the previous row’s result as its reference). Seed, seed lock, and automatic Gemini watermark removal before saving.

<img alt="Auto Flow: Quality, references &amp; watermark removal" src="docs/screenshots/en/image-settings.webp" width="760">

### Flow Video - three modes

Text, Compose (video from images and characters) and Start / End frames. Start and end images are distributed for you: start only, 1 start - N ends, N starts - 1 end, chain 1:2→2:3, pairs 1:2→3:4. Veo 3.1 models (Fast, Lite, Lower, Quality) and Omni Flash; download 720p, 1080p or 4K and follow each video’s progress.

<img alt="Auto Flow: Flow Video - three modes" src="docs/screenshots/en/flow-video.webp" width="760">

### Random video duration

Use one fixed duration or Random: fully random (no repeats back to back), by formula (videos per length, optional shuffle each round) or by tags like `[4s]`, `{6s}`, `&lt;8s&gt;` written in the prompt. Available lengths depend on the model.

<img alt="Auto Flow: Random video duration" src="docs/screenshots/en/video-duration.webp" width="760">

### Reference image library

Drag images into the library, name them, and let the extension attach them to rows by prompt: Keyword (the first 3 letters match) or Exact (the full name). Naming check and How to call columns suggest what to type; you can also drop an image straight onto a row.

<img alt="Auto Flow: Reference image library" src="docs/screenshots/en/library.webp" width="760">

### Character library

Save characters with an image, personality and voice (free local previews of preset voices, or a custom voice synthesised and previewed on Flow), then call them with `@name` in Flow Image and Compose mode. A character without a custom voice is sent as a plain reference image, so it is fast and costs nothing extra.

<img alt="Auto Flow: Character library" src="docs/screenshots/en/characters.webp" width="760">

### Multi-task queue

Every Add to queue creates a task with its own settings; rename, edit, reset, pause, resume or skip it. Retry failed rows, run only selected rows, filter by status, auto-retry on temporary errors. Export prompts to a file, edit them and import them back to regenerate exactly the rows you changed.

<img alt="Auto Flow: Multi-task queue" src="docs/screenshots/en/queue.webp" width="760">

### File naming &amp; folders

Save straight to Downloads or one folder per task. Pick a naming pattern (row number, prompt, time, date, prefix) or build your own, set the separator and length, and preview the file name. Resolution suffixes (_2K, _1080p, _4k…) are added automatically.

<img alt="Auto Flow: File naming &amp; folders" src="docs/screenshots/en/file-naming.webp" width="760">

### Log &amp; Flow account

The top bar shows your Flow account, its tier and credits left, and warns when 4K is ticked on a non-Ultra account. The log records every step with plain-language error hints; copy it or save it as TXT. Closing the panel doesn’t stop the batch, which keeps running in the Flow tab; reopen it and your session is restored.

<img alt="Auto Flow: Log &amp; Flow account" src="docs/screenshots/en/log.webp" width="760">

---

## Plans

Plans pay for the automation tool only - you still need your own Google Flow account (Gemini Pro / Ultra), and how much you can generate depends on that account. No auto-renewal. Prices are shown inside the extension, and you pay there too.

| Plan | What you get |
|---|---|
| **Basic** | 1 thread, 5 prompt lines, 1 task · 1 image / 1 video per prompt · Video: Text and Start / End modes · Character library, Gemini watermark removal |
| **Lite** | 10 threads, unlimited prompts, 10 tasks · 4 images / 4 videos per prompt · Every video mode and reference mode · Image upscale 2K/4K, video 1080p/4K, auto retry · Extension only (no desktop app) |
| **Plus** | Everything in Lite · Also [G-Labs Studio](https://duckspace.net/en/g-labs-studio/) Plus: Grok, Meta AI, GPT Image 2, workflow, video editing |
| **Max** | Everything in Plus · Unlimited queue, up to 1000 threads · [G-Labs Studio](https://duckspace.net/en/g-labs-studio/) Max, including the MCP &amp; REST API server |

---

## Requirements and details

| | |
|---|---|
| **Requires** | Google Chrome |
| **Accounts** | A Google account with access to Google Flow + Google sign-in to load your plan |
| **Permissions** | Storage, downloads, Google sign-in; only accesses flow.google.com, the license server and googleapis.com (to read your email) |
| **Languages** | 11 languages, including English and Vietnamese |
| **Version** | [See the latest version on the Chrome Web Store](https://chromewebstore.google.com/detail/auto-flow-prompt-automati/lhcmnhdbddgagibbbgppakocflbnknoa) · Chrome updates it automatically |

---

## Permissions and privacy

| Permission | Why |
|---|---|
| `storage`, `unlimitedStorage` | Save prompts, queue, results, settings and the image/character library in the browser. Library images are stored inside the extension, so the default 10 MB quota is lifted. |
| `downloads`, `downloads.open` | Save results to your Downloads folder and open a file when you click it in the results table. |
| `identity`, `identity.email` | Sign in with Google to load your plan. |
| `alarms` | A periodic license check in the background. |
| `flow.google.com` | Run the generation engine inside your signed-in Flow tab. |
| `glab.duckmartians.info` | The license server. |
| `www.googleapis.com` | Read your Google email after sign-in. |

Auto Flow runs no AI models itself. It submits your prompts to Google Flow through your own signed-in session and never collects passwords. Prompts, images, videos, the queue and settings stay in your browser and go straight to Google Flow. The license server only receives your Google email, a sign-in token and a random install ID. See the [Privacy Policy](https://duckspace.net/privacy.html#en).

---

## Where your data lives

| What | Where |
|---|---|
| Images | `Downloads/AutoFlow/Image` by default, with a `Task_<timestamp>` subfolder per task (or saved directly, if you choose) |
| Videos | `Downloads/AutoFlow/Veo` by default, same per-task subfolders |
| Prompts, queue, results, settings, image and character library | The extension's local browser storage (`chrome.storage.local`) |

Removing the extension deletes its browser storage; files already in Downloads stay.

---

## Troubleshooting

**Nothing starts / "Sign in with Google to load data from the server"** - sign in with Google in the extension, or press **Refresh status** so your plan limits load.

**"Could not open a Google Flow tab"** - open `https://flow.google.com/` in the same browser, sign in to Google, then press Start again.

**"You are not signed in to Google Flow"** - sign in on the `flow.google.com` tab. The extension picks it up automatically.

**"Flow tab not responding"** - reload (F5) the `flow.google.com` tab and try again.

**"Your licence is being used on another device"** - one account runs on one device at a time. Sign in again to continue here.

**4K is ticked but the run won't start** - 4K needs a Google Flow Ultra account. Untick 4K or sign in to Flow with an Ultra account.

**Flow returns 403 / "requesting too fast"** - a temporary rate limit from Flow. Lower the thread count, wait a few minutes (or change IP with a VPN/proxy) and retry.

**"Daily image/video quota exhausted"** - your Flow account's quota for the day is used up. This comes from your Google plan, not from Auto Flow.

**A mode is locked and the plan table opens** - that feature is not in your current plan. Upgrade from the plan badge in the top bar.

---

<sub>Auto Flow is an independent tool, not affiliated with, sponsored or endorsed by Google. Google, Google Flow, Veo and Gemini are trademarks of Google LLC. You are responsible for complying with Google Flow's terms.</sub>

---

## FAQ

**Can I use it for free?**<br>
Yes - the Basic plan: 1 thread, 5 prompt lines, 1 image or 1 video per prompt, video in Text and Start / End modes (720p). Batch runs need Lite, Plus or Max.

**Does a plan mean unlimited generation?**<br>
No. Plans pay for the automation tool only. Images and videos are made by your own Google Flow account (Gemini Pro / Ultra) and use its credits and quota.

**Does the extension generate images/videos itself?**<br>
No. Auto Flow runs no AI models; it submits your prompts to Google Flow through your own signed-in session, just as if you did it by hand. It never collects passwords.

**Does closing the control panel stop the batch?**<br>
No. The batch runs inside the Flow tab, so it keeps going and your session is restored when you reopen the panel. Don’t close the Flow tab while it runs.

**Where are results saved?**<br>
In Chrome’s Downloads folder - directly or one subfolder per task, with file names from the pattern you choose. If Chrome asks where to save each file, turn that option off in Chrome’s download settings.

**What do I need for 4K video?**<br>
Lite or higher and a Google Flow Ultra account. If you tick 4K on a non-Ultra account, the extension warns you right in the top bar.

**Do I have to start over to fix a prompt?**<br>
No. Click the icon in the Prompt column to export your prompts to a file, edit it and import it back: only the rows whose text changed go back to waiting and are generated again.

**How is it different from G-Labs Studio?**<br>
Auto Flow works with Google Flow only, on one account. [G-Labs Studio](https://duckspace.net/en/g-labs-studio/) (included in Plus/Max) adds Grok, Meta AI, GPT Image 2, workflow, video editing, an MCP &amp; REST API…

**Where does my data go?**<br>
Prompts, images, videos, queue and settings stay in your browser and go straight to Google Flow. The license server only receives your Google email, a sign-in token and a random install ID. See the [Privacy Policy](https://duckspace.net/privacy.html#en).

**Where do I see prices and pay?**<br>
See prices and pay inside the extension (Upgrade in the top bar). The plan activates on the account you signed in with; press Refresh status after 1-3 minutes.

**How many devices per account?**<br>
One device at a time - signing in elsewhere signs the old session out.

**What happens when my plan ends?**<br>
Plans never auto-renew. When one ends the extension returns to Basic; your data in the browser stays as it is.

**Can I get a refund?**<br>
Yes, within the first 24 hours after payment - try the free Basic plan first. Details in the [Refund Policy](https://duckspace.net/refunds.html#en).

---

## Documentation

- [Detailed guide](docs/GUIDE.md): every page, option and tip

---

## More tools

- [G-Labs Studio](https://duckspace.net/en/g-labs-studio/)
- [Auto Vids](https://duckspace.net/en/auto-vids/)
- [Auto Vibes](https://duckspace.net/en/auto-vibes/)
- [Auto Pics](https://duckspace.net/en/auto-pics/)
- [See every app](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Auto Flow is an independent tool, not affiliated with, sponsored or endorsed by Google. Google, Google Flow, Veo, Nano Banana and Gemini are trademarks of Google LLC. You are responsible for complying with Google Flow’s terms.</sub>
