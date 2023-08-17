## Installation

All you need to install the template is running the npm command.

```
npx create-mufferplate@latest
```

It will ask you some questions for your preference. The options are

- Single Output
  - Single CSS with Bootstrap and single JS output
  - Single CSS with Tailwind and single JS output
- Multiple CSS using Bootstrap and multiple JS output

If you choose a multiple output, it will create multiple CSS files per page and multiple JS files per page. You can call the specific CSS or JS file from the php file you working on.

If you choose a single output, it will create single CSS and JS output and you can use these files on whenever you want.

## Configuration

If you install the multiple output, it will call specific files according to the pages you're working on. There is a trick on multiple output. When you create PHP files in theme folder, it will exclude header, footer and header-page.php files and generate CSS/JS files with the same name of the php file you created. For example, if you create trying.php, it will create trying.scss inside src/css/pages directory and trying.js inside src/js/pages directory. You can disable it from mufferplate.js file by removing `generateFiles` functions and the lines it called from.

## Scripts

You may find a little much npm scripts to run. I did it to give you flexibility on files you're working on. 

For Bootstrap projects, it will compile SCSS files and watch the partials located in other directories.
For Tailwind projects, it will compile CSS file and minify depend on the NODE_ENV. It is hardcoded in npm scripts but you can remove it if you want.

For JS bundling, you need to send your development or production as parameter. For example if you are working on development `node mufferplate.js development` or `node mufferplate.js` is enough. It will read argument, if it can't find any of it, it will read NODE_ENV. As the last option it will use "development" automatically. For productions, same steps are available.
