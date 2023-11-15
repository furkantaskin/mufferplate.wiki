## Installation

All you need to install the template is running the npm command.

```
npx create-mufferplate@latest
```

It will ask you some questions for your preference. The options are

- Single Output
  - Single CSS with Bootstrap and single JS output
  - Single CSS with Tailwind and single JS output
  - Single CSS with custom utilities and JS output
- Multiple CSS using Bootstrap and multiple JS output

If you choose a multiple output, it will create multiple CSS files per page and multiple JS files per page. You can call the specific CSS or JS file from the php file you working on.

If you choose a single output, it will create single CSS and JS output and you can use these files on whenever you want.

## Options

Mufferplate comes with its own JS bundler powered by [esbuild](https://esbuild.github.io). You can configure this bundler from `mufferplate.config.js` or `mf.config.js`. Also you can change extensions if you are using different JS standards (CommonJS or ESM).
