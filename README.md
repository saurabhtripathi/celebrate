# Celebrate

A small web app for phones. Add a message such as "Happy Anniversary" and up to 20 photos, then tap the screen: a firework shoots up and bursts, with one of the photos in a glowing circular frame at its centre. Tap many times for many fireworks, each with a different photo. Frames never overlap each other, the message, or the controls.

The whole app is one file, `index.html`, with no build step and no backend. It is meant to be hosted on GitHub Pages.

## Features

- Sticky message at the top of the screen, with three presets or any text up to 40 characters.
- Up to 20 photos. Each is centre-cropped to a square and downscaled on the device, then saved in the browser so they are still there next time.
- Tap anywhere to launch a firework at that spot. A photo appears in the centre of the burst inside a glowing ring, stays for a few seconds, then fades out.
- Photos cycle in a shuffled order so every photo gets used before any repeats.
- Frames are placed so they never overlap; if the tapped spot is taken, the firework is aimed at the nearest free spot.
- Synthesised launch whistle, boom and crackle (no audio files). Sound can be toggled.
- Auto mode launches a firework every couple of seconds.
- Share as a link: your message and photos are saved to your GitHub repository and the link opens the fireworks with them on any phone. Includes a WhatsApp button, the phone's native share sheet, and copy link.
- Works as a home-screen app on iPhone and Android (Add to Home Screen).

## Using it

1. Open the page on your phone.
2. Type a message or tap a preset.
3. Tap the photo box and pick up to 20 photos.
4. Tap Start celebrating, then tap the screen anywhere.
5. Use Edit to change the photos or message, Sound to mute, Auto for a hands-free show.

Photos are stored only in your browser (localStorage) unless you create a share link.

## Sharing via WhatsApp

Because the app is a static page, the shared photos need somewhere to live. Celebrate uses the GitHub repository that hosts the page: when you create a link, it commits the cropped photos and a small `manifest.json` into `shares/<id>/` on your branch, and the link points at them. The recipient's phone loads them straight from GitHub.

One-time setup on your phone:

1. Tap Share as a link.
2. Follow the link to create a fine-grained personal access token on GitHub. Under Repository access choose Only select repositories and pick this repository. Under Permissions set Contents to Read and write. Generate the token and copy it.
3. Paste the token. The repository field is filled in from the page address when hosted on GitHub Pages; the branch can be left blank to use the default branch.
4. Tap Create link. Photos upload in parallel and are committed in a single commit.
5. Tap Share on WhatsApp, or use Share... for the phone's share sheet, or Copy link.

The token is kept in the browser on that device only. Tap Forget token on this device to remove it, and revoke it on GitHub if the phone is lost.

Notes:

- The repository must be public so that recipients can load the photos without signing in (GitHub Pages for personal accounts requires this anyway).
- Anyone who has the link can open it. The photos are public files in your repository under `shares/`. Delete a folder there to take a link down.
- The link works immediately after creation via `raw.githubusercontent.com`; the copy served by GitHub Pages catches up after the next Pages deploy, about a minute later.
- Each share adds the photos to the repository history, roughly 50 to 100 KB per photo.

## Hosting on GitHub Pages

1. Create a public repository, for example `celebrate`.
2. Copy `index.html` and `README.md` into it, commit and push.
3. In the repository settings open Pages, choose Deploy from a branch, select the branch and the root folder, and save.
4. After a minute the app is live at `https://<your-username>.github.io/celebrate/`.

To update the app, push a new `index.html`.

## Development

Open `index.html` in a browser. For the share feature during local development, fill in the repository as `owner/repo` by hand, since it cannot be read from a `localhost` address. Shared links created locally still work because they carry the repository name.

Browser notes:

- Sound starts after the first tap, as browsers require a user gesture before playing audio.
- Full screen is offered where the browser supports it; iPhone Safari does not, so use Add to Home Screen there for a full-screen experience.
