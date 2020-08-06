# Prerequisites

- npm
- TypeScript

## Getting Started

Install client side dependencies

```bash
npm install
```

Run jest based unit tests

```bash
npm run test
```

Build TypeScript and bundle assets

```bash
npm run build
```

Bundle assets, this is necessary if you plan do deploy an internal build of the client dependencies.

```bash
npm run bundle
```

## Common Build Errors

### 'tsc' is not recognized as an internal or external command

Install TypeScript

```bash
npm install -g typescript
```
