# Writebook

### Instantly publish your own books on the web for free, no publisher required.

Writebook is an easy-to-use application for publishing content on the web.
Content is authored in Markdown, and books can contain picture pages, chapters, and title pages.
Books can be published privately or publicly, and are searchable.

## How to get Writebook

Writebook is distributed as a Docker image.
The simplest way to install and run it is by using [ONCE](https://github.com/basecamp/once).

To get started, paste this snippet into a terminal on the machine where you want to install Writebook:

```sh
curl https://get.once.com/writebook | sh
```

## Deploying manually with Docker

If you'd rather set the Docker image up yourself, you can use `docker run` or `docker compose` to do that.
The official image is `ghcr.io/basecamp/writebook`.

The included [compose.yaml](./compose.yaml) runs Writebook alongside other containers without binding host ports.
It connects Writebook to an existing Docker network used by your reverse proxy and stores application data in a named volume.
Create the shared network before starting the app:

```sh
docker network create proxy
docker compose up -d
```

If your reverse proxy network has a different name, set `PROXY_NETWORK` when running Compose:

```sh
PROXY_NETWORK=web docker compose up -d
```

Configure your reverse proxy to send requests to `http://writebook:80` and terminate HTTPS there.
`DISABLE_SSL=1` disables Writebook's built-in HTTPS handling; do not publish the container's ports directly to the internet in this setup.
To use Writebook's built-in SSL instead, remove `DISABLE_SSL`, connect directly to the container's ports, and configure `SSL_DOMAIN`.

To persist the storage of the application, the Compose setup mounts a Docker volume to `/rails/storage`.

You can configure the SSL setting with the following environment variables:

- `SSL_DOMAIN` - enable automatic SSL via Let's Encrypt for the given domain name
- `DISABLE_SSL` - alternatively, set `DISABLE_SSL` to serve over plain HTTP

## Connecting AI agents

Agents like Claude and ChatGPT can read and change books through an MCP server
that you run next to Writebook. To let Writebook work with it, set:

- `MCP_SERVER_URL` - the MCP server's address followed by `/mcp`, like `https://mcp.example.com/mcp`
- `MCP_SERVER_SECRET` - a secret of at least 32 characters that the MCP server also has

[Running the MCP server](https://github.com/basecamp/writebook-cli/blob/main/doc/mcp-server.md) explains how to set up both, with ONCE or by hand.

## Running in development

Install dependencies:

```sh
bin/setup
```

Start the development server:

```sh
bin/dev
```
