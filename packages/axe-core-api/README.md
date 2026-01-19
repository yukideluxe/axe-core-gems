# `axe-core-api`

The `axe-core-api` gem provides a collection of methods which interface as an API for Axe.

This is the foundational package used by other gems in this repository (`axe-core-rspec`, `axe-core-cucumber`, etc.), but can also be used directly with any test framework or webdriver.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'axe-core-api'
```

And then execute:

```bash
bundle install
```

## Usage

### Test Framework Agnostic Approach

The `axe-core-api` gem provides a low-level API that works with any test framework (Minitest, RSpec, Test::Unit, etc.) and any webdriver (Capybara, Selenium, Watir).

#### Basic Example with Capybara

```ruby
require 'axe/core'
require 'axe/api/run'

# In your test
def test_accessibility
  visit '/some-page'

  # Create an audit run
  axe_run = Axe::API::Run.new

  # Execute the audit
  results = Axe::Core.new(page).call(axe_run)

  # Check for violations
  assert results.passed?, results.failure_message
end
```

#### With Selenium WebDriver

```ruby
require 'selenium-webdriver'
require 'axe/core'
require 'axe/api/run'

driver = Selenium::WebDriver.for :chrome
driver.get 'https://example.com'

# Run accessibility audit
results = Axe::Core.new(driver).call(Axe::API::Run.new)

if results.passed?
  puts "No accessibility violations found!"
else
  puts results.failure_message
end
```

### Minitest Integration

Here's how to integrate axe-core with Minitest system tests:

```ruby
# test/application_system_test_case.rb
require 'test_helper'

class ApplicationSystemTestCase < ActionDispatch::SystemTestCase
  driven_by :selenium, using: :headless_chrome

  # Helper method for accessibility testing
  def assert_accessible(context = nil, **options)
    require 'axe/core'
    require 'axe/api/run'

    # Create an audit run
    axe_run = Axe::API::Run.new

    # Apply context if provided
    axe_run = axe_run.within(context) if context

    # Apply options
    axe_run = axe_run.excluding(options[:exclude]) if options[:exclude]
    axe_run = axe_run.checking_only(*options[:rules]) if options[:rules]
    axe_run = axe_run.skipping(*options[:skip_rules]) if options[:skip_rules]

    # Run the audit
    results = Axe::Core.new(page).call(axe_run)

    # Assert no violations
    assert results.passed?, results.failure_message
  end
end

# test/system/accessibility_test.rb
require 'application_system_test_case'

class AccessibilityTest < ApplicationSystemTestCase
  test "home page is accessible" do
    visit root_url
    assert_accessible
  end

  test "page section is accessible" do
    visit some_url
    assert_accessible '#main-content'
  end

  test "page with exclusions" do
    visit some_url
    assert_accessible exclude: '#advertisement'
  end
end
```

### API Reference

#### `Axe::API::Run`

The `Run` class provides a chainable API for configuring accessibility audits.

##### Methods

###### `within(selector)` - Inclusion

Specify which elements should be checked. Accepts:

- A CSS selector string
- An array of selectors
- A hash for iframe contexts

```ruby
# Simple selector
run = Axe::API::Run.new.within('#main')

# Multiple selectors
run = Axe::API::Run.new.within('#header', '#main')

# IFrame selector
run = Axe::API::Run.new.within(iframe: '#my-frame', selector: '#content')
```

###### `excluding(selector)` - Exclusion

Specify which elements should be ignored. Same syntax as `within`.

```ruby
# Exclude sidebar
run = Axe::API::Run.new.excluding('#sidebar')

# Exclude multiple elements
run = Axe::API::Run.new.excluding('#ads', '.popup')
```

###### `according_to(*tags)` - Standards

Specify which accessibility standards to check against.

```ruby
# Single standard
run = Axe::API::Run.new.according_to(:wcag2a)

# Multiple standards
run = Axe::API::Run.new.according_to(:wcag2a, :wcag2aa)
```

Available tags:

- `:wcag2a` - WCAG 2.0 Level A
- `:wcag2aa` - WCAG 2.0 Level AA
- `:wcag21a` - WCAG 2.1 Level A
- `:wcag21aa` - WCAG 2.1 Level AA
- `:section508` - Section 508
- `:best-practice` - Best practices

See [axe-core rules documentation](https://github.com/dequelabs/axe-core/blob/master/doc/rule-descriptions.md) for all available tags.

###### `checking(*rules)` - Additional Rules

Check additional rules beyond the default or specified tags.

```ruby
run = Axe::API::Run.new.checking(:label, :tabindex)

# With standards
run = Axe::API::Run.new.according_to(:wcag2a).checking(:tabindex)
```

###### `checking_only(*rules)` - Exclusive Rules

Check only specific rules, excluding all others.

```ruby
run = Axe::API::Run.new.checking_only(:label, :color-contrast)
```

###### `skipping(*rules)` - Skip Rules

Skip specific rules while checking all others.

```ruby
run = Axe::API::Run.new.skipping(:color-contrast)

# With standards
run = Axe::API::Run.new.according_to(:wcag2aa).skipping(:color-contrast)
```

###### `with_options(options_hash)` - Custom Options

Pass custom options directly to axe-core.

```ruby
run = Axe::API::Run.new.with_options(runOnly: { type: 'tag', values: ['wcag2a'] })
```

##### Method Chaining

All methods are chainable:

```ruby
run = Axe::API::Run.new
  .within('#main', '#header')
  .excluding('#sidebar')
  .according_to(:wcag2a, :wcag2aa)
  .skipping(:color-contrast)
```

#### `Axe::Core`

The `Core` class handles loading axe-core and executing audits.

```ruby
# Initialize with a page/driver object
core = Axe::Core.new(page)

# Run an audit
results = core.call(Axe::API::Run.new)
```

#### Audit Results

The audit returns an `Axe::API::Audit` object with:

##### `passed?`

Returns `true` if no violations were found.

```ruby
results.passed? # => true or false
```

##### `failure_message`

Returns a detailed message about violations.

```ruby
puts results.failure_message
# => Found 3 accessibility violations:
#    1) color-contrast: Elements must have sufficient color contrast...
```

##### `results`

Returns the raw results object with:

- `results.violations` - Array of violation objects
- `results.passes` - Array of passed rules
- `results.incomplete` - Array of incomplete checks
- `results.inapplicable` - Array of inapplicable rules

```ruby
results.results.violations.each do |violation|
  puts "Rule: #{violation.id}"
  puts "Impact: #{violation.impact}"
  puts "Description: #{violation.description}"

  violation.nodes.each do |node|
    puts "  Element: #{node.target}"
    puts "  HTML: #{node.html}"
  end
end
```

### Configuration

#### Custom axe-core Source

```ruby
Axe::Configuration.instance.jslib_path = "path/to/custom/axe.js"
```

#### Legacy Mode

For compatibility with older versions of axe-core:

```ruby
Axe::Configuration.instance.legacy_mode = true
```

See [error-handling.md](../../error-handling.md) for more information.

## Examples

### Test Only a Specific Section

```ruby
# Only test the main content area
results = Axe::Core.new(page).call(
  Axe::API::Run.new.within('#main-content')
)
```

### Exclude Dynamic Content

```ruby
# Skip advertisements and live chat
results = Axe::Core.new(page).call(
  Axe::API::Run.new.excluding('#ads', '#chat-widget')
)
```

### Test Against Specific Standards

```ruby
# Check WCAG 2.1 AA compliance
results = Axe::Core.new(page).call(
  Axe::API::Run.new.according_to(:wcag21aa)
)
```

### Skip Specific Rules

```ruby
# Skip color contrast checks (useful during development)
results = Axe::Core.new(page).call(
  Axe::API::Run.new.skipping(:'color-contrast')
)
```

### Complex Example

```ruby
# Test main content against WCAG 2.1 AA,
# excluding the sidebar and advertisements,
# but skip color contrast checks
results = Axe::Core.new(page).call(
  Axe::API::Run.new
    .within('#main-content')
    .excluding('#sidebar', '.ad-banner')
    .according_to(:wcag21aa)
    .skipping(:'color-contrast')
)
```

## Testing in CI/CD

### GitHub Actions Example

```yaml
name: Accessibility Tests

on: [push, pull_request]

jobs:
  accessibility:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v2
      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: 3.2
          bundler-cache: true

      - name: Run accessibility tests
        run: bundle exec rake test:system
```

### Handling Violations

You can choose to:

1. **Fail the build** (recommended for new projects)

   ```ruby
   assert results.passed?, results.failure_message
   ```

2. **Log violations** (for gradual adoption)

   ```ruby
   if !results.passed?
     warn results.failure_message
   end
   ```

3. **Track violations over time**
   ```ruby
   current_count = results.results.violations.count
   assert current_count <= BASELINE_VIOLATIONS, "Violations increased!"
   ```

## Integration with Other Frameworks

### RSpec

For RSpec, use the [`axe-core-rspec`](../axe-core-rspec) gem which provides the `be_axe_clean` matcher.

### Cucumber

For Cucumber, use the [`axe-core-cucumber`](../axe-core-cucumber) gem which provides Gherkin steps.

## Resources

- [axe-core API Documentation](https://github.com/dequelabs/axe-core/blob/develop/doc/API.md)
- [axe-core Rule Descriptions](https://github.com/dequelabs/axe-core/blob/master/doc/rule-descriptions.md)
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [Error Handling Guide](../../error-handling.md)

## Contributing

See [CONTRIBUTING.md](../../CONTRIBUTING.md) for development setup and contribution guidelines.

## License

This project is licensed under the Mozilla Public License 2.0 - see the [LICENSE](../../LICENSE) file for details.
