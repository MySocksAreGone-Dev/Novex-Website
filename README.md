# Novex Website

Official Novex Client website.

## Local preview

Install Node.js 22 or newer. The site has no npm dependencies.

```sh
npm run dev
```

Open http://127.0.0.1:4173. To generate the static site, run `npm run build`; files are written to `dist/`.

## Update release information

Edit `site.config.mjs` to set the current version and public GitHub release URLs. The download buttons link to the official Novex repository. Never place tokens or credentials in this repository.

## Downloads

Novex 1.0.1 provides a Windows 10/11 x64 installer and an x86_64 RPM for Fedora 44 and compatible RPM based distributions. Website screenshots are real captures from Novex 1.0.0, taken with a clean profile while signed out of Minecraft. The Modrinth modpack browsing screen is the live launcher UI; sections that require an instance show the genuine empty state.

## Deployment

The GitHub Actions Pages workflow builds and deploys the site on pushes to `main`. Select GitHub Actions as the Pages build source in the repository settings.

The launcher source and license are at https://github.com/MySocksAreGone-Dev/Novex.
