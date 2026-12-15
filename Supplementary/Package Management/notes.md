# Package Management

## Facts
- ```npm``` is scoped to the folder that contains ```package.json```. Each app (client/server) has its own ```package.json``` so npm commands must be run inside that folder by navigating (cd) into it first.
- After cloning a GitHub project, always run ```npm install``` to install dependencies before running any npm scripts.
- ```PATH``` decides which executable runs first when multiple versions exist; fixing the ```PATH``` order in System Properties resolves version conflicts.
- In a monorepo, you can have many ```package.json``` files.
- Node Version Manager (nvm) is used to install and switch between different Node.js versions.

## Syntax
**pnpm-workspace-yaml**
```yaml 
packages:
  - "apps/*"
  - "packages/*"
```
- If ```pnpm install``` throws ```“packages field missing or empty”``` in a monorepo, make sure ```pnpm-workspace.yaml``` defines the packages paths like this.

## Terminal Commands
### Node Version Manager

**Node Version Manager**
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
```
- This installs nvm (Node Version Manager).
- After installing nvm, you can install Node.js using nvm.


- ```nvm install 20``` This command downloads and installs Node.js version 20 on your system using Node Version Manager.
- ```nvm use 20``` This command switches your current terminal to use Node.js version 20.


### Pnpm

**Production server**
```bash
pnpm build
pnpm start
```
- `pnpm build` creates the production build.
- `pnpm start` runs the production server.
- Uses the optimized production build.
- Better performance than development mode.
- No Hot Reload.


### Windows terminal

**Update applications**
```bash
winget upgrade --all
```
- Updates all applications managed by `winget`.
- Does **not** update Windows itself.
- Use `winget upgrade` first to see which applications have updates available.


### Bun

- `bun create elysia task-api` creates a new ElysiaJS project named `task-api` using Bun.

## Tools
- Notes


