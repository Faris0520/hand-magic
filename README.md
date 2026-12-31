# Hand Magic

A no-build, single-page webcam particle demo. Open `index.html` from a local server or an HTTPS origin so the browser can request camera access.

```sh
python3 -m http.server 4173
```

Then visit `http://localhost:4173`. Three.js and MediaPipe Tasks Vision load from pinned jsDelivr versions (`0.170.0` and `0.10.21`). Camera frames and hand landmarks are processed in the browser; if camera access or tracking is unavailable, the page switches to mouse mode.

The camera tracks up to two hands. When both are visible, each hand controls its own half of the particle field. In mouse mode, move the pointer to bring up the open-palm nebula. Press `1` for open palm, `2` for fist, `3` for pinch, `4` for peace sign, and `0` for the spiral galaxy. Press `P` to pause motion, `S` to toggle sound effects, and `H` to hide or show the interface. Sound stays off until you turn it on.