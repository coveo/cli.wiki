## Global recommendations

To use the Coveo CLI for UI purposes, we recommend using [`nvm`](https://github.com/nvm-sh/) with an LTS (Long Term Support) version of Node.js (see [Node.js Releases](https://nodejs.org/en/about/releases/)).
> Note: The Coveo CLI will not 'switch' the Node version you're using and the requirements listed below still stand when using nvm. In other words, you need to ensure that you use a Node version that meets the following requirements _before_ running Coveo CLI commands.

## Commands requirements

The following table describes the software requirements needed to execute certain Coveo CLI commands:

| Command | Node.js | npm | npx |
|---------|------|-----|-----|
| `ui:create:react` | ✔️ (v.10.16.0 or higher) | ✔️ | ✔️  |
| `ui:create:vue` | ✔️ (v.12.21.0 or higher) | ✔️ | ✔️ |
| `ui:create:angular` | ✔️ (v.12.21.0 or higher) | ✔️ | ❌  |

> Notes: npx and npm are typically automatically installed with recent versions of Node.js.