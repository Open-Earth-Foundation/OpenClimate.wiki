The goal of this document is to explain how to run and write tests for OpenClimate's UI.

Ideally, this should work for both Open Earth Foundation devs, and Open Source contributors.

# Testing tools

### jest
This project includes unit tests to ensure the quality and reliability of the code. The tests are written using Jest and React Testing Library.
### Running Tests
To run the tests, follow the steps:
1. Make sure you have all the dependancies installed by running `npm install --legacy-peer-deps` in the root dir of the project.
2. Run the following command:
``npm run test``
This will run all the tests in the `**__test__**` directory. Each test file should be named woth the format `**<ComponentName>.tests.tsx**`.



- cypress

# Mocks, properties, state

- TBD, how it works

# Test coverage measurement

- TBD, jest --coverage

# Running tests at deploy time

- TBD, how it's done
