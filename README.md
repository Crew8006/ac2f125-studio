# ac2f125 Track Porting Studio website

The built web app is published with GitHub Pages:

**https://crew8006.github.io/ac2f125-studio/**

The web studio accepts track folders and ZIP files up to 2 GB.

It also shows an estimated lap time card. The estimate adds up the time along the AI racing line speeds, or falls back to a rough guide from lap length and corners. It is not an F1 25 lap time.

The workflow in `.github/workflows/deploy.yml` downloads the built site and publishes it on every push to `main`.
