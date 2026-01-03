# Playwright Test Project

A modern end-to-end testing project using Playwright with TypeScript support.

## Installation

1. Install dependencies:
```bash
npm install
```

2. Install Playwright browsers:
```bash
npx playwright install
```

## Running Tests

- Run all tests:
```bash
npm test
```

- Run tests in UI mode:
```bash
npm run test:ui
```

- Run tests in debug mode:
```bash
npm run test:debug
```

- Run tests in headed mode (see browser):
```bash
npm run test:headed
```

- Generate test code using Codegen:
```bash
npm run codegen
```

## Project Structure

```
playwright-project/
├── tests/              # Test files (.spec.ts)
├── playwright.config.ts # Playwright configuration
├── package.json        # Project dependencies
└── README.md          # This file
```

## Configuration

The `playwright.config.ts` file contains:
- Test directory settings
- Browser configurations (Chromium, Firefox, WebKit)
- Mobile device emulation
- Reporter settings
- Web server configuration

## Viewing Test Results

After running tests, view the HTML report:
```bash
npx playwright show-report
```

## Documentation

For more information, visit [Playwright Documentation](https://playwright.dev)
