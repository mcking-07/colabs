# colabs

Umbrella repository for standalone Google Colab notebooks.

## Overview

Each project lives in its own git repository and is tracked here as a git submodule:

- [`inference/`](https://github.com/mcking-07/colab-inference): Anthropic- and OpenAI-compatible open-weight inference server on Google Colab behind a Cloudflare Named Tunnel.

## Setup

1. Clone this repository with submodules:

   ```sh
   git clone --recursive https://github.com/mcking-07/colabs.git
   ```

2. To pull submodule updates in an existing clone, run:

   ```sh
   git submodule update --init --recursive
   git config --local submodule.recurse true
   ```

3. Before your first change inside a submodule, switch it to `main` and enable on-demand submodule pushes:

   ```sh
   git -C inference switch main
   git config --local push.recurseSubmodules on-demand
   ```

## For Agents

Read [`AGENTS.md`](./AGENTS.md) before editing this repo.

## Contributing

Before opening a pull request, run `npx markdownlint-cli '*.md'`.

## License

[MIT](./LICENSE)
