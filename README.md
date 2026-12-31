# ac2f125 Track Porting Studio website

The built web app is published with GitHub Pages:

**https://crew8006.github.io/ac2f125-studio/**

The web studio accepts track folders and ZIP files up to 2 GB.

It also shows an estimated lap time card. The estimate runs a simple 2026 F1 car model along the racing line, using track shape to set corner, braking and acceleration speeds. It is a game-style estimate, not a measured lap time.

The workflow in `.github/workflows/deploy.yml` downloads the built site and publishes it on every push to `main`.
