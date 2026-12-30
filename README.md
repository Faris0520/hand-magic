# Hand Magic

A no-build, single-page webcam particle demo. Open `index.html` from a local server or an HTTPS origin so the browser can request camera access.

```sh
python3 -m http.server 4173
```

Then visit `http://localhost:4173`. Three.js and MediaPipe Tasks Vision load from pinned jsDelivr versions (`0.170.0` and `0.10.21`). Camera frames and hand landmarks are processed in the browser; if camera access or tracking is unavailable, the page switches to mouse mode.

Move the pointer to bring up the open-palm nebula in mouse mode. Press `1` for open palm, `2` for fist, `3` for pinch, `4` for peace sign, and `0` for the spiral galaxy. Press `P` to pause motion and `H` to hide or show the interface.