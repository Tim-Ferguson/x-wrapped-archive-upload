# X Wrapped: archive upload (browser side)

This is the code that runs **in your browser** on [x-wrapped.timo.gg/archive-upload](https://x-wrapped.timo.gg/archive-upload), the page where you can hand in your X archive to get your Wrapped.

It is published so you can check one thing for yourself: **what leaves your device when you use the page.** Every change to the page is committed here.

## The short answer

You pick the `.zip` X gave you. Your browser opens it on your own device, takes out **one kind of file, your posts (`data/tweets.js`)**, and uploads only that. The zip itself is never uploaded.

## What is sent

When you choose a file, the page makes three requests to `x-wrapped.timo.gg`:

| # | Request | What it carries |
|---|---|---|
| 1 | `start` | A one-time token from Cloudflare's "are you human" check. Nothing from your archive. |
| 2 | `put` | Your posts file, gzip-compressed. One request per posts file (big accounts have several: `tweets.js`, `tweets-part1.js`, …). |
| 3 | `done` | The number of posts files sent. Nothing from your archive. |

That's all. Your handle is not sent separately, and neither are any file names from your computer.

### What's inside the posts file

`tweets.js` is sent as X wrote it, unedited. For each of your posts and reposts it holds:

- the text, the post's ID, and when it was posted
- its like and repost counts as of the day X made the archive
- who it replied to and who it mentions
- links, hashtags, and the web addresses of attached photos and videos (the addresses, not the files)
- the app it was posted from, its language, and its edit history
- a location, **only** on posts you chose to tag with one

These are your public posts, or, for a protected account, the posts your followers can see.

## What is never sent

The page never opens these, so they cannot leave your device:

- direct messages
- your email address, phone number and other account details (`account.js`)
- likes, bookmarks, blocks, mutes and follows
- contacts, ad data, IP history and everything else in `data/`
- every photo and video file

## How the code guarantees it

Everything is in [`index.html`](index.html), in one `<script>` at the bottom. The parts that matter:

- **Which files are taken from the zip.** One pattern decides, and it matches only the posts files:

  ```js
  const POSTS_IN_ZIP = /(^|\/)data\/tweets?(-part\d+)?\.js$/i;
  ```

  `postsFromZip()` reads the zip's list of names, keeps the entries that match, and extracts only those. Other entries are never decompressed.
- **A check that it really is a posts file.** Each file must begin with `window.YTD.tweets.partN = [`. Anything else is refused before any upload.
- **The upload.** `send()` is the only function that talks to the server, and it is called three times, for the three requests in the table above.
- **Reading your handle.** `ownerOf()` works out whose posts they are so the page can greet you by name. It runs on your device, and its result is only shown to you. When the upload finishes, the page offers a link to the status page with your handle in its address; your handle goes to the site only if you follow that link.

The zip is opened with [zip.js](https://github.com/gildas-lormeau/zip.js) (`zip.min.js`, version 2.7.57, unmodified, BSD 3-Clause: see `LICENSE-zip.js`). It reads the zip's index and then only the entries asked for, which is why a multi-gigabyte archive opens in seconds.

## Check it yourself

1. Open the page, then your browser's developer tools (**F12**, or **⌥⌘I** on a Mac), and choose the **Network** tab.
2. Drop your archive on the page.
3. Look at the requests to `/archive-upload/api/`. You'll see `start`, one `put` per posts file, and `done`. The `put` is a few megabytes, your posts compressed, however large your zip is.

You can also skip the zip: unzip the archive yourself and give the page just `data/tweets.js`.

## Other things your browser loads

As on most websites, loading the page itself fetches a few things that have nothing to do with your archive: the page's fonts (Google Fonts), Cloudflare's human-check script, and Cloudflare's page-view beacon. None of them receive any part of your archive.

## What this repo is not

It covers the browser side only: the page and the zip reader it loads. The page here is a copy; it is developed alongside the rest of the site and copied here on every change.
