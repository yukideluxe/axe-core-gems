# axe-core-gems

[![Join our Slack chat](https://img.shields.io/badge/slack-chat-purple.svg?logo=slack)](https://accessibility.deque.com/axe-community)

This repository contains 6 packages/gems, which can be used for automated accessibility testing powered by [axe core][axe-core].

The gems are as below:

- [`axe-core-api`](./packages/axe-core-api/README.md)
- [`axe-core-capybara`](./packages/axe-core-capybara/README.md)
- [`axe-core-cucumber`](./packages/axe-core-cucumber/README.md)
- [`axe-core-rspec`](./packages/axe-core-rspec/README.md)
- [`axe-core-selenium`](./packages/axe-core-selenium/README.md)
- [`axe-core-watir`](./packages/axe-core-watir/README.md)

## Getting Started

### Framework-Specific Integration

For RSpec or Cucumber users, use the framework-specific gems:

1. Choose a webdriver (Capybara, Watir, or Selenium)
2. Choose your testing framework (RSpec or Cucumber)

Then, add the respective gems to your application:

```ruby
# For RSpec + Capybara
gem 'axe-core-rspec'
gem 'axe-core-capybara'

# For Cucumber + Watir
gem 'axe-core-cucumber'
gem 'axe-core-watir'
```

### Test Framework Agnostic Approach

**For Minitest, Test::Unit, or other test frameworks**, use the low-level API directly:

```ruby
gem 'axe-core-api'
gem 'axe-core-capybara'  # or axe-core-selenium or axe-core-watir
```

Then in your tests:

```ruby
require 'axe/core'
require 'axe/api/run'

def test_accessibility
  visit '/some-page'

  results = Axe::Core.new(page).call(Axe::API::Run.new)
  assert results.passed?, results.failure_message
end
```

See the [`axe-core-api` documentation](./packages/axe-core-api/README.md) for comprehensive examples with Minitest and other frameworks.

Please refer to respective README for detailed installation, usage & configuration notes.

## Philosophy

We believe that automated testing has an important role to play in achieving digital equality and that in order to do that, it must achieve mainstream adoption by professional web developers. That means that the tests must inspire trust, must be fast, must work everywhere and must be available everywhere.

## Manifesto

1. Automated accessibility testing rules must have a zero false positive rate
2. Automated accessibility testing rules must be lightweight and fast
3. Automated accessibility testing rules must work in all modern browsers
4. Automated accessibility testing rules must, themselves, be tested automatically

## Contributing

Read the documentation on [contributing][contributing]

[contributing]: ./CONTRIBUTING.md
[axe-core]: https://github.com/dequelabs/axe-core
