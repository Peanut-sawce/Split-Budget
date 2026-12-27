# Split Budget PWA

## Run locally

```bash
python3 -m http.server 4173
```

Open `http://localhost:4173`.

## Deploy to Render

1. Push this folder to GitHub/GitLab/Bitbucket.
2. In Render, choose **New > Blueprint** and select the repository.
3. Render will use `render.yaml` to build and start the lightweight Node static-file server.

For an existing Node web service, use `yarn` as the build command and `yarn start` as the start command.

Alternatively, create a **Static Site** manually:
- Build command: leave empty
- Publish directory: `.`

Render provides HTTPS, which is required for installation and service-worker offline support.

## Install on a phone or tablet

- Android/Chrome: open the Render URL, tap **Install app** or **Add to Home screen**.
- iPhone/iPad/Safari: tap **Share**, then **Add to Home Screen**.
