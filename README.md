# Kentucky Bladeworks

Static one-page site for Kentucky Bladeworks, a mobile knife sharpening service based in Nicholasville, KY, serving Nicholasville and Lexington.

Open `index.html` locally, or serve the folder:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Booking goes to the Tally form at https://tally.so/r/o9O5Xb. Phone (802) 729-0175. Email bryan@kentuckybladeworks.com.

## Static hosting

The site is plain HTML, CSS, and JavaScript. `dist/` is the static output folder and contains the same files as the repository root.

- Cloudflare Pages: no build command, output directory `dist`.
- GitHub Pages: the `Deploy GitHub Pages` workflow publishes `dist/` on pushes to `main`. The `CNAME` file is `kentuckybladeworks.com`.
