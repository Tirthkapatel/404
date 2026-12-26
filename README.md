# 404 Page

A clean, friendly 404 error page built with HTML, CSS and Bootstrap —
an animated background, a clear message, and a working "Go to Home"
button so lost visitors can find their way back.

## Features

- Large, unmistakable 404 heading over an animated background
- Friendly "Looks like you're lost" message
- "Go to Home" button linking back to the site root (`/`)
- Responsive layout (Bootstrap grid) with a mobile viewport

## Use it in your project

1. Copy `index.html` and `style.css` into your project.
2. Point your server or host at `index.html` for missing routes
   (for example, a custom 404 page in your hosting settings).
3. Change the "Go to Home" link (`href="/"`) if your home page lives
   somewhere else.

## Run it locally

```bash
git clone https://github.com/Tirthkapatel/404.git
cd 404
# then open index.html, or serve the folder:
python3 -m http.server 8000
```

## License

MIT — see [LICENSE](LICENSE).

Made by Tirth Kapatel.
