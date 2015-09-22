Frontend can be a nightmare of unmaintained low quality modules. Preference is given to proven and established standards, tools and libraries. 

# Bases
JS is written in ES5 CommonJS modules, in order to be able to use the vast amount of tools existing. We're following Drupal 8 coding standards. No need to read them, everything is checked with ESlint. 

# Build system
The goal is to limit the different components involved in building the final JS file(s).

## [npm](https://www.npmjs.com/package/npm)
Used to handle third party library dependencies as well as provide the scripts to run the production and dev build (through the package.json file).

## [Browserify](https://www.npmjs.com/package/browserify)
Provides a way to bundle all the dependencies. It's simple and straightforward to use and works very well.

## [UglifyJS](http://lisperator.net/uglifyjs/)
Not much competition there. Create minified version of the js and corresponding source maps for dev and debugging purposes.


# Libraries
The goal is to have small modules that are the least opinionated possible. Due to the nature of the project React is the corner stone of the architecture, the other components were chosen afterwards to work well with it. 

## [Ampersand.js](https://ampersandjs.com/)
Simple and discreet modules providing specific capabilities. We use it for routing and UI state management.

## React
React was originally chosen because it seemed to align philosophically with pipeviz. React is built around immutable state and unidirectional data flow (both central tenets in the pipeviz database design), and building performant, comprehensible systems based on those ideas. Not all applications necessarily fit with this outlook, but pipeviz very much so does; in particular, React will probably make it very easy, and fast, to facilitate the "time travel" mode that we expect will be crucial for many of our visualizations.

## D3.js
Proven library for complex visualization. Depending on the kind of viz, we might not need it everywhere.

## lodash
a.k.a. bits of underscore we need.

## [Graphlib](https://github.com/cpettitt/graphlib/wiki)
Graphlib is a JavaScript library for creating and modifying directed and undirected graphs. In addition to a core graph API, it also comes with implementations for many common graph algorithms.

