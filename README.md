# Grovefold

Do five street trees reveal the mix on a block? Test a small survey against San Francisco’s inventory and map where four estimators struggle.

[Open Grovefold](https://winterlabs.srv1165436.hstgr.cloud/grovefold/) · [Watch the 53-second film](https://winterlabs.srv1165436.hstgr.cloud/grovefold/watch.html) · [Read the project notes](projects/grovefold/README.md)

[![Grovefold film poster](projects/grovefold/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/grovefold/watch.html)

Built for [I-GUIDE Spatial AI Challenge 2027](https://i-guide.io/spatial-ai-challenge-2027/). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/grovefold/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/grovefold/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py grovefold
```

To test the hosted app and film playback, run `python test/flows.py grovefold --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/grovefold/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/eb371d86c19fa00debaaa20ffb0db4527760dd2a/projects/grovefold/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/eb371d86c19fa00debaaa20ffb0db4527760dd2a/motion/grovefold) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/grovefold.mp4) or read the [captions](projects/grovefold/captions.vtt). The film’s SHA-256 digest is `1ddb22d21b4586c51a5c320147870eb935085d1e0d59fd72e368c37907336c5c`.
