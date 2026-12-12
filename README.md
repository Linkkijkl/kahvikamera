# Kahvikamera

Hosted at: <https://kattila.linkkijkl.fi>
API hosted at: <https://kattila-api.linkkijkl.fi>

## To-do list

- [ ] Add coffee inference model
- [ ] Add background service workers for PWA
- [ ] Re-evaluate using [hugo](https://gohugo.io) instead of zola
- [ ] Add a devcontainer config

## Development

This project uses the static site generator Zola. It is generally packaged for most operating systems, but the easiest environment setup will be with docker compose.

### Local tools

- [Zola](https://www.getzola.org/documentation/getting-started/installation/)

`zola serve`
Go to [zola docs](https://www.getzola.org/documentation/getting-started/cli-usage/#serve) if this does not work.

### Docker compose

`docker compose up`

When you are done `docker compose down`

## Deployment

Since this project builds a static site, all that is needed is a static site host. The content to be published on the site host will be in the `/public` directory.
