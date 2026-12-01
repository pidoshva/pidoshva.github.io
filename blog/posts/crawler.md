I just made a little crawler pet for the Mac, based on some procedural animation stuff I'd been seeing online.

It's called **[crawler](https://github.com/pidoshva/crawler)**. It's a small spider that walks around your desktop, follows the cursor or roams on its own, and highlights the words it walks over.

![crawler walking across a page, highlighting the words it steps on](https://raw.githubusercontent.com/pidoshva/crawler/main/docs/hero.gif)

## What it does

- **Walks on real legs.** Each leg is solved with inverse kinematics, so the steps adapt to where it's going instead of playing a canned animation.
- **Reads the screen.** It uses Apple's on-device text recognition to find words near it and highlight them. Nothing is saved or sent anywhere, and it still works without the permission, it just ignores text.
- **Does things when idle.** It eats words and lets them grow back, wraps them in silk, spins a web, or takes a nap until you come back.
- **Makes sound.** Every footstep plays a soft note, generated live rather than recorded.
- **Five designs.** Different looks and color palettes, all on the same skeleton.

![the crawler eating a word, then highlighting words as it walks](https://raw.githubusercontent.com/pidoshva/crawler/main/docs/pet.gif)

It's a native Swift app, about 1.4 MB, and runs as a click-through overlay, so it never gets in the way. There's also a terminal control panel that shows a live preview of the spider while you change settings.

![the crawler control panel in a terminal](https://raw.githubusercontent.com/pidoshva/crawler/main/docs/panel.png)

## Try it

On macOS 14 or newer:

```sh
curl -fsSL https://raw.githubusercontent.com/pidoshva/crawler/main/install.sh | bash
```

Then run `crawler` to open the control panel. `crawler uninstall` removes everything.

The code is on **[GitHub](https://github.com/pidoshva/crawler)** under MIT.
