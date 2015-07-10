# Step 1) Installing a development environment

Virtual Atom Smasher (VAS) is a stand-alone Javascript application, therefore you will need some basic utilities first:

## Installing Node.js

Node.js provides the javascript run-time required for some server-side operations, such as building the sources. You can install [node.js from here](https://nodejs.org/).

## Installing LESSC

The CSS sources in the project are quite big and messy, therefore we are using [less](http://lesscss.org/) to simplify this process. You will need the `lessc` compiler. Install it globally in your system using `npm` from node.js:

```bash
$ npm install -g less
```

## Install a test server

VAS will try to download resources dynamically from the web via XHR Requests. Such requests will be blocked if you are browsing the game through the `file:///` protocol. Therefore you will need any WebServer capable of serving static files in order to test your sources.

Node.js provides the `http-server` tool, ready-to-use tool for such purposes. To install it use:

```bash
$ npm install http-server -g
```