# Node.js, NPM and NPX requirements.

## Global recommendations

If you are using the Coveo CLI for UI purposes, we recommend using `nvm` (see [here](#About-NVM) for more info) with the LTS (Long Term Support) version of [Node.js](https://nodejs.org/en/)

## Commands requirements

Some commands require the installation of some development tools. You can refer to the following table for those.

| Command | Node.js | npm | npx |
|---------|------|-----|-----|
| `ui:create:react` | ✔️ (v.10.16.0 at least) | ❌ | ✔️  |
| `ui:create:vue` | ✔️ (v.12.21.0 at least) | ❌ | ❌ |
| `ui:create:angular` | ✔️ (v.12.21.0 at least) | ✔️ <sup>1</sup> | ❌  |

> Notes: npx and npm are typically already installed if you have a recent version of Node.js installed.

## About NVM

NVM (a.k.a. Node Version Manager) is a utility program allowing users to install and use several Node.js versions with relative ease.
You can found more information about it on their [repo](https://github.com/nvm-sh/).
> Note: The Coveo CLI will not 'switch' the Node version you're using and the requirements listed above still stand when using NVM, meaning that you'll need to ensure that you 'use' a compatible Node version with NVM _before_ running the command.