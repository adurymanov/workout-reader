# workout-reader

The website for **Workout Reader**, an iOS app that reads a `.workoutplan` file
and puts the training week it describes on an Apple Watch.

Three static pages, no build step, no JavaScript, no third-party anything —
which is the same claim the privacy policy makes, so the site had better keep
it too.

| Page | Why it exists |
| --- | --- |
| [`index.html`](index.html) | What the app is |
| [`privacy/`](privacy/index.html) | The privacy policy the App Store listing points at |
| [`support/`](support/index.html) | The support page the App Store listing points at |

Served by GitHub Pages from `main` at
<https://adurymanov.github.io/workout-reader/>. `.nojekyll` is there to hand the
files over as they are rather than run them through Jekyll.

The policy text is kept in step with `Docs/AppStore/privacy-policy.md` in the app
repository, which is where it is written.

The format itself lives in
[workoutplan-format](https://github.com/adurymanov/workoutplan-format) — it
belongs to the format, not to this app.
