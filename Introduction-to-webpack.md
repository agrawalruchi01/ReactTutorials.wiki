## What is Webpack?
Webpack is a module bundler, it takes all the javascript files, process them and converts to single JavaScript file or a handful of files (sometimes called a bundle), which makes it easier to include in an HTML page.

Note: if node js is not installed please refer https://github.com/agrawalruchi01/ReactTutorials/wiki/Understanding-Basics-:-Javascript,-Javascript-engine,-node-JS-and-npm

## **How to install webpack?**

First do `npm init`. Create folder lets say ReactTutorials
```
mkdir ReactTutorials
cd ReactTutorials
npm init
```
Once `npm init` is finished, it will create package.json inside the current folder

Assuming we're in a directory with a package.json file, we can add webpack
```
npm install webpack
```
Better version is 
```
npm install --save-dev webpack
```
Note the use of the **--save-dev** option: this installs webpack as a dev dependency. Any code which is necessary to build your project during development, but not when running in the browser, should be a dev dependency. We don't want to bundle unnecessary code into our app.

## Webpack Configuration
Webpack is most commonly configured using a separate config file: `webpack.config.js`.This file must export a configuration object, or a function which returns a configuration object as shown in below sample `module.exports` function

Note: Since version 4.0.0, webpack does not require a configuration file to bundle your project. Nevertheless, it is incredibly configurable to better fit your needs.

**Sample webpack.config.js** (will explain different concepts one by one), 
```
module.exports = () => {
  return {
    mode: production,
    entry: './index.js',
    output: {
      filename: 'bundle.js',
    },
  }
}
```
## Core Concepts[1]
* Entry
* Output
* Loaders
* Plugins
* Mode

### Entry
Its the input module which webpack needs to use to build its dependency graph, it will figure out all other dependencies automatically.By default its value is `./src/index.js` or we can modify it as shown below
```
module.exports = () => {
  entry: './path/to/my/entry/file.js'
};
```
### Output
Output property tells webapck where to emit the output file (bundle file, remember in start we said webpack will take all the js and create a bundle). It defaults to ./dist/main.js for the main output file and to the ./dist folder for any other generated file.
output.path specifies the path for bundle
output.filename specifies the filename for bundle

```
module.exports = {
  entry: './path/to/my/entry/file.js',
  output: {
    path: './path/to/output/',
    filename: 'my-first-webpack.bundle.js'
  }
};
```

### Loaders
Webpack only understands JavaScript and JSON files. Loaders allow webpack to process other types of files.
For example, let's say I am working on react and want to use .jsx files or working on typescript using .ts or .tsx file, We can add the required loaders for those files inside the loader section.

**Loaders have two properties in your webpack configuration:** (Loader has other properties also but these two are commonly used)<br/> 
**test**  - property identifies which file or files should be transformed.<br/>
**use** - property indicates which loader should be used to do the transforming.

**Example of adding a loader for tsx files**
```
module.exports = {
  output: {
    filename: 'my-first-webpack.bundle.js'
  },
  module: {
    rules: [
      test: /\.tsx?$/,
      use: 'ts-loader',
    ]
  }
};
```
Note: /\.tsx?$/ is the regex, dont if we put it in quotes it will not be same.

### Plugins
Plugins can be leveraged to perform a wider range of tasks like bundle optimization, asset management and injection of environment variables.

In order to use a plugin, you need to require() it and add it to the plugins array. Most plugins are customizable through options. Since you can use a plugin multiple times in a configuration for different purposes, you need to create an instance of it by calling it with the new operator.

```
const HtmlWebpackPlugin = require('html-webpack-plugin'); //installed via npm
const webpack = require('webpack'); //to access built-in plugins

module.exports = {
  module: {
    rules: [
      { test: /\.txt$/, use: 'raw-loader' }
    ]
  },
  plugins: [
    new HtmlWebpackPlugin({template: './src/index.html'})
  ]
};
```

### **Mode**
Mode can have three possible values 'production', 'development' or 'none'.
```
module.exports = {
  mode: 'development'
};
```

There are many more configurable parameters please refer https://webpack.js.org/concepts/

## References
1. https://webpack.js.org/concepts/

