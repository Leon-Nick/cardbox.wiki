## Introduction

The purpose of this wiki is to educate newly minted web developers on the tools, technologies, libraries, and frameworks used in the creation and maintenance of this project.

## Concepts

- [Webpage Layout, Styling, & Scripting](wiki/webpage-layout,-styling,-&-scripting)
- [NodeJS: The All-In-One Server, Package Manager, & Runtime Environment](wiki/nodejs:-the-all-in-one-server,-package-manager,-&-runtime-environment)
- [Browser Rendering: Canvas & WebGL](wiki/browser-rendering:-canvas-&-webgl)
- [Server-Client Communication: WebSockets & HTTP Long Polling](wiki/server-client-communication:-websockets-&-http-long-polling)

## Libraries

  - [PixiJS](wiki/pixijs)
  - [Socket.IO](wiki/socket.io)
  - [ExpressJS](wiki/expressjs)

## Development Tools

  - [Sass](wiki/sass)
  - [Typescript](wiki/typescript)
  - [ParcelJS](wiki/parceljs)
  - [Nodemon](wiki/nodemon)
  - [Concurrently](wiki/concurrently)

## Step By Step Processes

### Developing the app

- the developer opens a command line in the project folder
- they type `npm run dev`
- the Node process reads the `"scripts"` subfield of the project's top-level `package.json`
- it resolves `dev` to a [concurrently](wiki/concurrently) command, which runs the following commands in parallel:
  - `browser-watch`, which is defined under `/browser/package.json` as an alias for a [parcel](wiki/parceljs) command
  - `server-watch`, which is defined under `/server/package.json` as an alias for a [typescript](wiki/typescript) compiler command
  - `server-dev`, which is an alias for a [nodemon](wiki/nodemon) command
- taken together, this means that:
  - whenever the developer edits one of the server source files, it triggers a recompilation into javascript, which triggers a server restart
  - whenever the developer edits one of the browser source files, it triggers a parcel automatic recompilation, which also triggers a server restart

### Using the app

- the user navigates to the website's URL
- their browser sends the server a request
- the server responds by sending a bundle of HTML, Javascript, and CSS (the front-end component of the web app)
- once their browser loads the HTML and Javascript:
  - the Socket.IO script begins attempting to establish a live connection to the server
  - the Pixi script begins rendering a graphical sandbox to the `<canvas>` element defined in the HTML
- if all goes well, the user's browser now has an interactive sandbox, updating live as it exchanges data streams with the server