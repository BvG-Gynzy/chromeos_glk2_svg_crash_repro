# ChromeOS GLK 2: a small SVG crashes the browser

On Chromebooks with an Intel UHD Graphics 600 (Gemini Lake, "GLK 2") on ChromeOS 158, the whole browser exits with SIGTRAP (a failed `CHECK`)
as soon as it rasterizes a particular SVG at 24×24 device pixels at certain places on the page. Sometimes the whole device hangs and needs a hard power-off.

Found on an octopus (Bobba) Chromebook, ChromeOS 16868.39.0, Chrome 158.0.8127.135, display 1366×768, dpr 1.

## Files

- `minimal.html`: draws one `<img>` at a chosen position and height, only after you press **Draw**.
  The last draw is kept in `localStorage` and shown after a restart, and the values are mirrored in the URL.
- `crash.svg`: one thin filled path (a handwriting line) in a group with `rotate(10)`, taken from `notebook.svg`.
- `notebook.svg`: the original 400×400 icon (a scrap-paper material icon in an exercise) that the path comes from.
- `notebook.png`: the same icon as a 192×192 PNG. It does not crash.

## Run

Live: https://bvg-gynzy.github.io/chromeos_glk2_svg_crash_repro/minimal.html?image=crash.svg&left=1195.919&top=68.737&height=24

Or locally:

```sh
python3 -m http.server 8090 --bind 0.0.0.0
```

On the Chromebook, maximize the browser window (1366×647 viewport) and open
`http://<host-ip>:8090/minimal.html?image=crash.svg&left=1195.919&top=68.737&height=24`, then press **Draw**.

## Results (GLK 2, dpr 1, 1366×647 viewport)

| Drawn | Result |
|---|---|
| `notebook.svg` at height 23.75 – 24.5 px, top right | crash |
| `notebook.svg` at height 23.5 or 24.75 px | no crash |
| only the paper sheets of `notebook.svg` | no crash |
| only its handwriting lines, or only line 6 (`crash.svg`) | crash |
| the lines without `rotate(10)` | no crash |
| the lines with `fill-rule="evenodd"` | crash |
| `crash.svg` at left 1195.919, top 68.737 | whole device hangs |
| `crash.svg` at left 1195, top 48 and higher (tested up to 68) | crash |
| `crash.svg` at left 1195, top 47 or 24 | no crash |
| `crash.svg` at left 24, top 68 or 24 | no crash |
| `notebook.png` at left 1195.919, top 68.737, height 24 | no crash |

Not tested: a GLK 3 (UHD Graphics 605) at exactly these sizes and positions.
