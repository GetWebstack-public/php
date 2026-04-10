# php — Hello World Templates

A set of ready-to-run "Hello World" templates for PHP. Each template is a standalone starting point: **fork the one you want, run it with `gws`, and start building**.

## Available Templates

| Template | Language | Framework |
|----------|----------|-----------|
| [php-drupal](./php-drupal) | PHP | [Drupal](https://www.drupal.org/) |
| [php-generic](./php-generic) | PHP | — |
| [php-magento](./php-magento) | PHP | [Magento](https://business.adobe.com/products/magento/magento-commerce.html) |
| [php-symfony](./php-symfony) | PHP | [Symfony](https://symfony.com/) |
| [php-wordpress](./php-wordpress) | PHP | [WordPress](https://wordpress.org/) |

## Getting Started

### 1. Create a GetWebstack account

Sign up for a free account at [app.getwebstack.com](https://app.getwebstack.com). You'll need it to initialise and manage your projects with the `gws` CLI.

### 2. Pick a template and fork it

Browse the templates above, choose the framework you want to work with, and fork that repository into your own GitHub account.

### 3. Install the GetWebstack CLI

```bash
curl -sSL https://getwebstack.com/install.sh | bash
```

### 4. Log in to GetWebstack

```bash
gws login
```

This authenticates the CLI with your GetWebstack account.

### 5. Initialise the project

Inside the forked project directory, run:

```bash
gws init
```

This discovers the application and generates the necessary configuration files to run it locally.

### 6. Start the application

```bash
gws up
```

This builds the application and starts it in a local Kubernetes cluster. Each template returns a simple `Hello World` response to confirm everything is working.

### 7. Start developing

The templates are intentionally minimal — just enough to get a working server running. Add routes, middleware, database connections, and anything else your project needs.

## Other Template Collections

| Collection | Description |
|------------|-------------|
| [.NET](https://github.com/GetWebstack-public/.NET) | Hello World templates for .NET (ASP.NET Core, Blazor, F#) |
| [go-projects](https://github.com/GetWebstack-public/go-projects) | Hello World templates for Go backends |
| [java](https://github.com/GetWebstack-public/java) | Hello World templates for Java and JVM languages |
| [js-ts-backend](https://github.com/GetWebstack-public/js-ts-backend) | Hello World templates for JavaScript and TypeScript backends |
| [js-ts-frontend](https://github.com/GetWebstack-public/js-ts-frontend) | Hello World templates for JavaScript and TypeScript frontends |
| [python-projects](https://github.com/GetWebstack-public/python-projects) | Hello World templates for Python backends |