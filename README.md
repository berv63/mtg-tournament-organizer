# MTG Tournament Organizer

Organize Magic The Gathering, MTG, tournaments and keep track of the results.

GitHub Actions builds a private image (`ghcr.io/berv63/mtg-tournament-organizer`) on every push to `master`, and [github-sync](https://github.com/berv63/github-sync) installs and updates it on the server, so no checkout is needed there.

It is served at `https://mtg.berv.us` by the shared Caddy edge proxy ([berv63/caddy](https://github.com/berv63/caddy)). The container publishes no ports of its own.

The image is built from the `Dockerfile` (Vite build, served by nginx:alpine). To build and run it locally: `docker compose -f docker-compose.yml -f docker-compose.local.yml up -d --build`.

## Development

Built with React, Tailwind CSS, and Vite. For local iteration without Docker:

`npm install`

`npm run dev`

## Usage

- Set up the number of players

- Input the names

- Click start

- Input the results on the table

- Results will update automatically.

## Rules

According to WOC winner takes 3 points and loser 0 points.

In case of a draw both get 1 point.

- [rules - WOC](https://www.wizards.com/ContentResources/Wizards/WPN/Main/Documents/Magic_The_Gathering_Tournament_Rules_PDF1.pdf) - Appendix C

## TODO

- More tournament modalities