## What is it?
Website for analysis of data by stakeholders like government officials, researchers, and policy makers (for creating insurance programs)

## Software pre-requisites
- A computer with MacOS (for PC users, use Ubuntu in a VM)
- Basic familiarity with the Terminal app
- Install Node.js and NPM manually
  - Get Node.js: Go to [[Node.js Downloads]](https://nodejs.org/en/download/) and choose the installer for MacOS. Follow the prompts to install.
  - Check Installation: Open Terminal and type `node -v` and `npm -v`. If you see version numbers (like v18.0.1), you're set! If not, the installation might need a do-over.

## Installation Guide
- Clone the repo: [[svelte-pi GitHub page]](https://github.com/Columbia-DESDR/Sliders)
- Start the site: `npm run dev`

## Modification Guide
1. Adding a New Page with an Existing Component
2. Making Components Interactive with chart

## Tech stacks used
1. Svelte framework (node): [Svelte NetNinja Crash Course](https://www.youtube.com/playlist?list=PL4cUxeGkcC9hpM9ARM59Ve3jqcb54dqiP)
2. Observable plot (for charts)
3. Tailwind CSS (for styling)
4. DuckDB Wasm (in-process SQL OLAP DBMS)
5. Convex (backend-as-a-service)