# Celebrate

A small web app for phones. Add a message such as "Happy Anniversary" and up to 20 photos, then tap the screen: a firework shoots up and bursts, with one of the photos in a glowing circular frame at its centre. Tap many times for many fireworks, each with a different photo. Frames never overlap each other, the message, or the controls.

The whole app is one file, `index.html`, with no build step and no backend. It is hosted on GitHub Pages at https://saurabhtripathi.github.io/celebrate/.

## Features

- Sticky message at the top of the screen, with three presets or any text up to 40 characters.
- Up to 20 photos. Each is centre-cropped to a square and downscaled on the device, then saved in the browser so they are still there next time.
- Tap anywhere to launch a firework at that spot. A photo appears in the centre of the burst inside a glowing ring, stays for a few seconds, then fades out.
- Photos cycle in a shuffled order so every photo gets used before any repeats.
- Frames are placed so they never overlap; if the tapped spot is taken, the firework is aimed at the nearest free spot.
- Synthesised launch whistle, boom and crackle (no audio files). Sound can be toggled.
- Auto mode launches a firework every couple of seconds.
- Private sharing: the message and photos are encrypted into one file that lives in this repository. The link opens the fireworks on any phone, and only people with the link, or the password you choose, can see the photos.
- Works as a home-screen app on iPhone and Android (Add to Home Screen).

## Using it

1. Open the page on your phone or computer.
2. Type a message or tap a preset.
3. Tap the photo box and pick up to 20 photos (on a computer you can also drag them in).
4. Tap Start celebrating, then tap the screen anywhere.
5. Use Edit to change the photos or message, Sound to mute, Auto for a hands-free show.

Photos stay in your browser (localStorage) unless you create a share file.

## Sharing a private link

The app is a static page, so the shared photos have to live somewhere. They live in this repository, but encrypted: the app packs the message and photos into one file, `album.bin`, using AES-256-GCM with a key derived from your password (PBKDF2, 200,000 rounds), all in the browser with the standard Web Crypto API. Nothing readable is ever stored on GitHub, and the key never leaves the link or your recipients.

To create a link, best done on a computer with the repository checked out:

1. Open the app, add the photos and message, and tap Share as a link.
2. Choose an album folder name, for example `anniversary`.
3. Optionally set a password. Leave it blank and the link itself becomes the key: a random secret is placed after the `#` in the link, which browsers never send to any server, so only people who have the link can open it. With a password, recipients are asked for it when they open the link.
4. Tap Create album file. The browser downloads `album.bin` and shows the link.
5. Put `album.bin` into `albums/<folder name>/` in the repository, commit and push. The link works about a minute later.
6. Share the link with the WhatsApp button, the phone's share sheet, or Copy link. The app remembers the last link you created.

The link looks like `https://saurabhtripathi.github.io/celebrate/#a=anniversary&k=...` (link-only) or `https://saurabhtripathi.github.io/celebrate/#a=anniversary` (password).

Notes:

- Anyone who has the full link (or the password) can open it and forward it; that is the nature of a link.
- To take an album down, delete its folder from the repository.
- Re-creating an album file generates a new key, so share the new link after replacing the file.
- Twenty photos make a file of roughly 1 to 1.5 MB.

### Plain albums

An unencrypted folder also works, for photos you do not mind being public: put `1.jpg`, `2.jpg`, and so on into `albums/<name>/` (or list other file names, one per line, in `photos.txt`), add an optional `message.txt`, and push. The link is `.../celebrate/#a=<name>`; `&t=Your%20text` in the link overrides the message. Photos of any size and shape are cropped on the fly.

## Hosting on GitHub Pages

The site is published from the `main` branch root of this repository. To update the app, push a new `index.html`; Pages redeploys in about a minute.

To host your own copy: create a public repository, add `index.html`, and in the repository settings under Pages choose Deploy from a branch, the branch, and the root folder.

## Development

Open `index.html` in a browser for the fireworks and the form. Opening albums needs the page served over HTTP (any static server), because browsers do not allow `fetch` on `file://` pages.

Browser notes:

- Sound starts after the first tap, as browsers require a user gesture before playing audio.
- Full screen is offered where the browser supports it; iPhone Safari does not, so use Add to Home Screen there for a full-screen experience.
- Encryption needs a secure page: https or localhost.
