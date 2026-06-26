# helmet-csp

[![npm version](https://img.shields.io/npm/v/@hunterxsirago1/helmet-csp.svg)](https://www.npmjs.com/package/@hunterxsirago1/helmet-csp)
[![Downloads](https://img.shields.io/npm/dm/@hunterxsirago1/helmet-csp.svg)](https://www.npmjs.com/package/@hunterxsirago1/helmet-csp)

**helmet-csp** is an Express middleware for setting the `Content-Security-Policy` header. It helps protect your application from Cross-Site Scripting (XSS) and data injection attacks by restricting the sources of executable scripts, styling, and other resources.

> **Note:** This is a modernized, standalone fork of the original `helmet-csp` package, fully rewritten with TypeScript and supporting both ESM and CommonJS.

## Installation

```bash
npm install helmet-csp
```

## Usage

```javascript
import express from 'express';
import contentSecurityPolicy from 'helmet-csp';

const app = express();

app.use(contentSecurityPolicy({
  useDefaults: true,
  directives: {
    defaultSrc: ["'self'"],
    scriptSrc: ["'self'", "trusted-scripts.com"],
    objectSrc: ["'none'"],
    upgradeInsecureRequests: [],
  },
}));

app.listen(3000, () => console.log('Server running on port 3000'));
```

## Modernization Features
- **TypeScript First:** Built with strict TypeScript. Type definitions are bundled automatically.
- **Dual Build System:** Supports both modern ECMAScript Modules (`import`) and legacy CommonJS (`require`).
- **Up-to-Date Security:** Maintained and tested against modern Node.js versions.

## License
MIT
