This page covers the review of current frontend frameworks widely used in web app development

# React
React is a declarative, efficient, and flexible JavaScript library for building user interfaces. It lets you compose complex UIs from small and isolated pieces of code called “components”.



React.Component
A component takes in parameters, called props (short for “properties”), and returns a hierarchy of views to display via the render method.

### Some observations

Codepen - a place to test out react

Babel javascript compiler - 

In React, function components are a simpler way to write components that only contain a render method and don’t have their own state. Instead of defining a class which extends React.Component, we can write a function that takes props as input and returns what should be rendered. Function components are less tedious to write than classes, and many components can be expressed this way.

key is a special and reserved property in React (along with ref, a more advanced feature). When an element is created, React extracts the key  property and stores the key directly on the returned element

### JSX
While JSX is completely optional, many people find it helpful for writing UI code — both with React and with other libraries.

JSX   is a syntax extension to JavaScript. We recommend using it with React to describe what the UI should look like.  instead of artificially separating technologies by putting markup and logic in separate files, React separates concerns with loosely coupled units called “components” that contain both.

[Babel Converter](https://babeljs.io/en/repl#?browsers=&build=&builtIns=false&spec=false&loose=false&code_lz=DwIwrgLhD2B2AEcDCAbAlgYwNYF4DeAFAJTw4B88EAFmgM4B0tAphAMoQCGETBe86WJgBMAXJQBOYJvAC-RGWQBQ8FfAAyaQYuAB6cFDhkgA&debug=false&forceAllTransforms=false&shippedProposals=false&circleciRepo=&evaluate=false&fileSize=false&timeTravel=false&sourceType=module&lineWrap=true&presets=es2015%2Creact%2Cstage-2&prettier=false&targets=&version=7.4.3&externalPlugins=) 

Adding JSX is a lot like adding a CSS preprocessor. The only requirement is to have Node.js installed on your computer.

React suits OO developers, good for single page apps

### What you need to build deploy react:
React has been designed from the start for gradual adoption, and you can use as little or as much React as you need.

You can use it like a normal javascript library on your html page. 

Build your react component in a .js file
Reference  the react component in a div, 

Then include your react component .js file before the </body> tag and the two react DOM  js files 
https://reactjs.org/docs/add-react-to-a-website.html

A lot of react developers use JSX, it’s a nicer way to develper react components. More intuitive language. You need node to use it/

### Toolchains:
Terminology used to describe how bulding and deploying works :  **toolchains**. 3 parts
1. Package manager eg. yarn, npm
1. Bundler eg. webpack, parcel
1. Compiler eg. babel
These set up your react project and provide a mechanism to build and deploy

Popular tool chains
* Create react app,   best way to start building a new single-page application in React.
* Next.js, static and server‑rendered applications built with React
* Gatsby, the best way to create static websites
* Neutrino
* Parcel
* Razzle
