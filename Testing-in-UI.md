The goal of this document is to explain how to run and write tests for OpenClimate's UI.

Ideally, this should work for both Open Earth Foundation devs, and Open Source contributors.

# Testing tools

### Jest
This project includes unit tests to ensure the quality and reliability of the code. The tests are written using Jest and React Testing Library.
### Running Tests
To run the tests, follow the steps:
1. Make sure you have all the dependancies installed by running `npm install --legacy-peer-deps` in the root dir of the project.
2. Run the following command:
```
npm run test
```
This will run all the tests in the `**__test__**` directory and output a summary of the test results in your terminal.

# Writing Tests
### Mocks, properties, state
All tests are located in the __tests__ directory. Each test file should be named woth the format `**<ComponentName>.tests.tsx**`.

When writing tests, we follow these best practices
- Write test cases for all possible scenarios and edge cases.
- Use describe and it blocks to organize your test cases.
- Use the render function from React Testing Library to render your components.
- Use the getBy* or queryBy* methods to get a reference to the elements you want to test.
- Use the expect function with Jest matchers to check that the component behaves as expected.

Here's an example of a test case for a component that renders a list of items:

```
import React from 'react';
import { render, screen } from '@testing-library/react';
import List from '../List';

describe('List component', () => {
  it('renders a list of items', () => {
    const items = ['Item 1', 'Item 2', 'Item 3'];
    render(<List items={items} />);
    const listElement = screen.getByRole('list');
    expect(listElement).toBeInTheDocument();
    items.forEach(item => {
      const itemElement = screen.getByText(item);
      expect(itemElement).toBeInTheDocument();
    });
  });
});
```
_From the example above you will note that the component being tested is first imported and then rendered. It accepts props which it uses to manage its local state._

In this example, we're using `describe` and `it` blocks to organize our test cases. We're rendering a List component with an array of items, and then using `getBy*` methods to get references to the list and each list item. We're then using the `expect` function with Jest matchers to check that the list and items are displayed correctly.

# Test coverage measurement

To help ensure that all parts of your code are tested, we use test coverage reports. You can generate a test coverage report by running the following command:

```
npm run test -- --coverage
```
When writing tests, aim for a test coverage of at least 80%.

# Running tests at deploy time

- TBD, how it's done
