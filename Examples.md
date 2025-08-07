# Examples

## Example Use Case: Displaying User Information

To help you get started with real-world development using the SDK, this chapter presents a simple but common scenario: displaying information about the currently logged-in user.

This example illustrates how you can implement the same functionality in different ways, depending on your preferred workflow, toolchain, or frontend requirements.

We’ll demonstrate three typical approaches:

1. [Raw HTML with PHP](https://github.com/jobrouter/php-sdk/wiki/Create-Html-Output): Output is directly generated in PHP.
2. [Twig Template Rendering](https://github.com/jobrouter/php-sdk/wiki/Render-Html-with-Twig): A cleaner separation of logic and presentation using the Twig templating engine.
3. [JSON Output](https://github.com/jobrouter/php-sdk/wiki/Create-Json-Output): Returning structured user data as JSON, suitable for frontend frameworks or AJAX-based components.

Each version uses the same SDK interface to access user information, but handles the output differently.

> [!NOTE]
> You can use these examples as starting points and adapt them to your own application structure or frontend stack.

## When to Use Which Approach?

Each rendering method serves a different use case. Here’s a quick guide to help you choose the right one for your custom application:

## [Raw HTML (PHP-based rendering)](https://github.com/jobrouter/php-sdk/wiki/Create-Html-Output)

Ideal for quick prototypes, admin tools, or simple outputs that don’t require much structure.

- :white_check_mark: Fast and straightforward
- :x: Becomes harder to maintain with growing complexity

## [Twig Templating](https://github.com/jobrouter/php-sdk/wiki/Render-Html-with-Twig)

Best suited for applications with a UI that needs to be cleanly separated from business logic.

- :white_check_mark: Easier to read and maintain
- :white_check_mark: Great for multi-language support and reusable templates
- :x: Requires including and configuring Twig (if not already part of your project)

## [JSON Output (e.g. for AJAX/REST)](https://github.com/jobrouter/php-sdk/wiki/Create-Json-Output)

Useful when building dynamic frontends (e.g. with JavaScript or React) or providing API-like endpoints.

- :white_check_mark: Ideal for asynchronous requests and modern UIs
- :white_check_mark: Can be reused by multiple clients (e.g. internal tools, dashboards)
- :x: Not directly human-readable in the browser