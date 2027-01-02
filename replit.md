# Running on Replit

This project is a self-contained static web app. It does not require package
installation or a build step.

The Replit workflow serves the project root with Python's built-in HTTP server
on port 5000:

```sh
python3 -m http.server 5000 --bind 0.0.0.0
```

Open the Replit preview to use the app. The GitHub tab requires a GitHub token
entered in the app; the rest of the page can be used without one.
