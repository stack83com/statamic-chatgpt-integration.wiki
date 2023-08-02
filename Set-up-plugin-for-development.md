# Working with Laravel Statamic Plugin Locally for Development

This guide will help you set up a local development environment for a Laravel Statamic plugin. You'll need to have Laravel and Composer installed on your system.

## Step 1: Create a New Laravel Project

Start by creating a new Laravel project:

```bash
composer create-project --prefer-dist laravel/laravel my_project_name
```

Navigate to the project directory:

```bash
cd my_project_name
```

## Step 2: Install Statamic

Next, install the desired version of Statamic by following the [official installation guide](https://statamic.dev/installation).

## Step 3: Create the Addons Directory

Create a new folder in the root of the project named 'addons'. Inside this, you will use the folder structure `addons/vendor/plugin`. For example:

```bash
mkdir -p addons/stack83/statamic-chatgpt-integration
```

## Step 4: Clone the Plugin from GitHub

Inside the plugin folder, clone the plugin from GitHub:

```bash
git clone https://github.com/stack83/statamic-chatgpt-integration.git addons/stack83/statamic-chatgpt-integration
```

## Step 5: Define the Plugin as Local

To make sure the plugin doesn't get downloaded and allows local development, add the following to your `composer.json` file:

```json
"repositories": [
    {
        "type": "path",
        "url": "addons/stack83/statamic-chatgpt-integration"
    }
]
```

## Step 6: Require the Package

You can require the package either by editing your `composer.json` file:

```json
"stack83com/statamic-chatgpt-integration": "@dev"
```

or by running the following command:

```bash
composer require stack83com/statamic-chatgpt-integration
```

## Step 7: Watch for Changes

Navigate to the plugin folder in your terminal:

```bash
cd addons/stack83/statamic-chatgpt-integration
```

Then run:

```bash
npm run watch
```

This will watch for changes and reload as needed.

## Step 8: Publish Your Changes

To publish your changes, you can either run:

```bash
composer update
```

or create a symlink:

```bash
ln -s /addons/stack83/statamic-chatgpt-integration/dist public/vendor/statamic-chatgpt-integration
```

## Conclusion

You can now make any changes and test them locally. Remember to follow the best practices for developing Laravel Statamic plugins to ensure a smooth development experience.
