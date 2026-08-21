# Test Dev Agent - Project Structure

A comprehensive testing setup with unit tests, integration tests, and fixtures.

## Directory Structure

```
├── src/
│   ├── math.js           - Math operations (add, subtract, multiply, divide)
│   ├── api.js            - API client functions
│   └── utils.js          - Utility functions (email validation, formatting, JWT parsing)
│
├── tests/
│   ├── unit/
│   │   ├── math.test.js  - Math function tests
│   │   └── utils.test.js - Utility function tests
│   │
│   ├── integration/
│   │   └── api.test.js   - API integration tests
│   │
│   ├── fixtures/
│   │   └── users.json    - Sample test data
│   │
│   └── setup.js          - Jest setup and custom matchers
│
├── jest.config.js        - Jest configuration
├── package.json          - Project dependencies and scripts
└── README.md             - This file
```

## Test Scripts

```bash
npm test              # Run all tests
npm run test:watch   # Run tests in watch mode
npm run test:coverage # Run tests with coverage report
npm run test:unit    # Run only unit tests
npm run test:integration # Run only integration tests
```

## Features

- **Unit Tests**: Testing individual functions in isolation
- **Integration Tests**: Testing API calls with mocked axios
- **Fixtures**: Sample JSON data for tests
- **Custom Matchers**: Custom Jest matchers (e.g., `toBeValidEmail`)
- **Coverage Thresholds**: Minimum 70% coverage required
- **Setup Hooks**: Global test setup with lifecycle hooks
