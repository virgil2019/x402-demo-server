# Data Seller with x402 - Express Server

An Express.js server with x402 payment protocol support for data selling applications.

## Overview

This is an Express server that implements HTTP 402 Payment Required protocol for data sales. x402 is a standard payment protocol that allows servers to charge for specific resources.

## Features

- ✅ Express.js framework
- ✅ TypeScript support
- ✅ x402 payment protocol integration
- ✅ Public and paid data endpoints
- ✅ Error handling

## Quick Start

### Install

```bash
npm install
```

### Development

```bash
npm run dev
```

Server runs on `http://localhost:3000`

### Production

```bash
npm run build && npm start
```

## API Endpoints

### Public

- `GET /health` - Health check
- `GET /api/data/public` - Public data

### Protected (require payment)

- `GET /api/data/premium` - Premium data (returns 402 if not paid)
- `POST /api/data/purchase` - Purchase dataset
- `GET /api/datasets` - List available datasets

## Project Structure

```
.
├── index.ts           # Main server
├── types/
│   └── index.ts      # Type definitions
├── package.json      # Config
├── tsconfig.json     # TypeScript config
└── README.md
```

## How x402 Works

1. Client requests protected resource
2. Server returns `402 Payment Required` with payment info
3. Client makes payment
4. Client retries request with payment proof
5. Server verifies and returns resource

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start dev server |
| `npm run format` | Format code |
| `npm run lint` | Lint code |

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js 4.x
- **Language**: TypeScript
- **Payment**: x402

## References

- [Coinbase x402](https://github.com/coinbase/x402)
- [HTTP 402](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402)

## License

MIT
