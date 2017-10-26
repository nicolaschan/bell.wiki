## Installation
Bell is a fairly standard [Node.js](https://nodejs.org) application. We use [travis-ci](https://travis-ci.org/nicolaschan/bell) to make sure our code builds and tests correctly.

1. Make sure you have the latest version of both `node` and `npm` installed.
2. Clone the repository: `git clone https://github.com/nicolaschan/bell.git`
3. Navigate to the repository: `cd bell`
4. Install dependencies: `npm install`
5. Build client code: `npm run build`
6. _(Optional)_ Run tests: `npm run test:manual` (or `npm test` if configured for it)
7. _(Optional)_ Install and start a [Redis server](https://redis.io) for saving analytics data
7. Edit configuration: `vim config.json` and enter your desired settings
8. Start server: `npm start`