# Mufferplate
Mufferplate is the combination of CSS and PHP files with JS bundler. It has two parts
1. `create-mufferplate`: It will generate folder according to the specific template.
2. `mufferplate`: It will help to bundle JS files.

I will try to explain their purpose step by step.

## Configuring Mufferplate

Mufferplate is using the power of esbuild and provides blazingly fast bundling as well as customisation (not much like Webpack or Babel but it has plenty options).

Available options are

| Option | Default Value | Description|
| ------ | ------ | ------ |
| `sourcemap` | `false` for build <br> `'inline'` for dev | Option to implement sourcemap. It will implement inline source map. | 
| `minify` | `false` for dev <br> `true` for build | It will minify final build but disabled in dev mode | 
| `entryPoints` | `src/js` | It gets string or array for entry points, if it detects directory in array, it will skip the other files and use directory as default. If any file or directory is not declared, it will look for `src/js` folder in main directory. | 
| `outdir` | `theme/assets/js` | Directory to generate bundled JS files. It will look for a single directory. |
| `treeshaking` | `true` | To remove unused code. Visit esbuild for detailed information | 
| `splitting` | `false` | It will split common imports to different chunks. If different JS files are importing the same file, then this file will be generated as chunk. It will automatically apply `module: 'esm'` to prevent errors. | 
| `chunkNames` | `[name]-[hash]` | Name of the generated chunks according to splitting. Visit esbuild for more information | 
| `signed` | `false` | To implement custom API. **Important: ** It will add a post request to my own API endpoint. It will send the url, visit date and site title to keep record of websites using my own template. I added this option to record my projects. You don't need to use this. | 
| `meta` | `false` | It will print which files are containing the final output JS file and their percentage |
| `dev` | None | You can use the options above for development stage excluding `splitting` and `chunkNames` |
| `build` | None | You can use the options above for building step excluding `splitting` and `chunkNames` |


You can use these options for both dev and build options. For example if you dont want to add sourcemap to dev but add to build. You can use something like this.

```js

/** @type {import('mufferplate').MufferConfig} */
export default {
  js: {
    enable: true,
    entryPoints: [`src/js`],
    outdir: `theme/assets/js`,
    dev: {
        bundle: true,
        logLevel: "warning",
        splitting: false,
        format: "iife",
        chunkNames: "chunks/[name]-[hash]",
        treeShaking: false,
        metafile: false,
        sourcemap: 'inline',
        minify: false,
        legalComments: "none",
    },
    build: {
        bundle: true,
        logLevel: "info",
        splitting: false,
        format: "iife",
        chunkNames: "chunks/[name]-[hash]",
        treeShaking: true,
        metafile: false,
        sourcemap: false,
        minify: true,
        legalComments: "eof",
        signed: true,
        obfuscate: false
    }
  },
  sass: {
    enable: true,
    inputFile: `src/css/scss/main.scss`,
    outputFile: `theme/assets/css/main.css`,
    depsDir: [`src/css/scss/**/*.scss`],
    dev: {
        polling: 10,
        watchDeps: true,
        sourcemap: true,
        style: "expanded",
        charset: false,
        verbose: false,
        signed: false,
    }, 
    build: {
        polling: 10,
        watchDeps: true,
        sourcemap: false,
        style: "compressed",
        charset: false,
        verbose: false,
        signed: true
    }
  }, 
  tailwind: {
    enable: false,
    postConfigPath: `mf_config/postcss.config.js`,
    twInputFile: 'src/css/app.css',
    twOutputFile: 'theme/assets/css/app.css',
    useScss: false,
    sass: {
      inputFile: 'src/css/scss/main.scss',
      outputFile: 'src/css/libs.css',
      depsDir: ['src/css/scss/**/*.scss'],
    }
  },
  purge: {
    file: "theme/assets/css/main.css",
    output: false,
    purgeCss: {
      content: ['./theme/*.php', './theme/template/*.php', './theme/assets/js/*.js', './inc/*.php'],
      safelist: ['swiper-pagination-bullet'],
      fontFace: false,
      keyframes: false,
      defaultExtractor: (content: string) =>
        content.match(/[\w-/:.-]+/g) || [],
    },
    desktopFirst: true,
  }
}
```

In final build, it will add link of repo and date of the build by default. This action cannot be disabled unless removed from the package code. You can do it from the `node_modules` or related folder.
