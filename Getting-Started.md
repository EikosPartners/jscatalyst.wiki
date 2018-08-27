# Getting Started

## Generator

  If you want to create an easy application that quickly provides JSCatalyst tools, the Yeoman generator can do just that. Install `yo` and the generator package `generator-jscatalyst`.

   ```
    $ npm install -g yo
    $ npm install -g generator-jscatalyst
   ```
Make a new directory and cd into it.

   ```
    $ mkdir myProject
    $ cd myProject
   ```
Run the generator. 

 ```
   $ yo jscatalyst
 ```
Yeoman will ask you several questions before initializing your project. Answer these questions as you see fit. 
Be sure to run the following commands from you project directory after it is created:

```
$ npm install
$ npm run serve
```
 

## Installation

  If you want to include JSCatalyst into an existing **Vue.js** project install the following **npm** packages in your project:
   
  ```bash
    npm install --save jscatayst
    npm install --save vuex
    npm install --save vuetify
  ```
--
## Store.js

>  If you already have a Vuex Store in your project, skip this section and see the [Main.js](https://github.com/EikosPartners/jscatalyst/wiki/Getting-Started#mainjs) section. 

Create a _store.js_ file at the top level of the _src/_ directory. Include the following code in _store.js_

```js
import Vuex from "vuex";
import Vue from "vue";

Vue.use(Vuex);

export const store = new Vuex.Store({});
```
This instantiates a store to manage state within your project. This is essential to using JSCatalyst as some components require access to store to communicate with other JSCatalyst elements. The store will be an essential part of the [Main.js](https://github.com/EikosPartners/jscatalyst/wiki/Getting-Started#mainjs) section of this guide. 


--
## Main.js