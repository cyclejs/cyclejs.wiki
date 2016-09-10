These are merely guidelines and not hard-fast rules you *must* follow. These are the techniques and best practices as they have been formed at [Sparks.Network](https://sparks.network) in a 40,000 + LOC (and growing) Cycle.js codebase.

## **Source Code** `src/`
---

All source code written by our developers are to be located inside of the `src/` folder,
which is then split up into multiple subfolders based on purpose and type.

### **index.js** `src/index.js`

This is the only file that is not contained within a subfolder of `src/` and is the beginning of the 
entire application. This file is responsible for importing and creating all Cycle.js drivers, 
snabbdom modules, and other side-effectful code. This is also where the application is started 
via `Cycle.run()`. This file is mostly boilerplate, and does not contain much, if any logic more complex
than checking for browser support features and providing shims/fallbacks for those features.

For example: 

```js
const history = supportsHistory()
  ? createHistory()
  : createHashHistory()
```

The above code snippet checks to see if the current browser supports the HTML5 History API, 
if it does, it creates an object to use the History API, otherwise it will fall back to using 
hash routing.

### **Components** `src/component`

Components are the building blocks for the application and are built to be reusable and are 
located in the `src/component` folder, which is also then split into multiple subfolders based 
on purpose and type.

Components are functions which have the following type signatures

```typescript
interface Component {
  (sources: Sources): Sinks
}

interface Sources {
  [name: string]: Stream | () => Stream 
}

interface Sinks {
  [name: string]: Stream | () => Stream
}

// example
function Component (sources: Sources): Sinks {    
  const click$ = sources.DOM.select('.clickable').events('click')

  const DOM = Stream.of( 
    div('.clickable', [])
  )

  return { DOM, click$ }
}
```

Components are functions that take `Sources` and return `Sinks`. 
This has become the best practice within the Cycle.js community.

`Sources` at Sparks.Network, as a best practice we have come to, is an object containing 
key value pairs of strings being the key, and the values are *always* a Stream or a 
function that returns a Stream.

`Sinks` at Sparks.Network, also hold the same best practice as `Sources`; An object containing 
key value pairs of strings being the key, and the values are *always* a Stream or a 
function that returns a Stream.

We purposefully avoid adding a second parameter of any kind to a Component function, as it changes the type signature, will always prefer to have predictability in amending the second parameter as a property of `Sources` instead.

#### Component Subfolder Structure and Naming

When creating a new Component, a new subfolder within `src/component` should be created. The name
of that folder should be a **Noun** that is describers what a component **is** and should
be written in [Pascal Case](http://c2.com/cgi/wiki?PascalCase). The only required file within the folder
is `index.js`. The structure should look like

For example:

```
src/
  component/
    ComponentRouter/
      index.js
      test.js
      styles.scss
      util.js
```

The use of `index.js` is to allow importing as such 

```js
import { ComponentRouter } from 'component/ComponentRouter'
```

Note that the above uses [named exports](http://www.2ality.com/2014/09/es6-modules-final.html) 
(see section 3.1) are preferred here. Named exports provide a consistent naming across all exports.
While [default exports](http://www.2ality.com/2014/09/es6-modules-final.html) (see section 3.2) allow 
for declaring your own name and can easily be inconsistent across multiple files that import the same 
component.

When a component requires specific styling, the name `styles.scss` or `styles.css` is always used for 
consistency and should be contained in the component folder directly. Sparks.Network makes use of 
[CSS Module](https://github.com/css-modules/css-modules) and ensures we don't have style conflicts.
These styles are imported in the index.js file just like any other `.js` file.

```js
// index.js
import styles from './styles.scss' // an object with classNames and IDs as keys 
```

When a component requires unit tests, the unit tests should be colocated with the Component at `Component/test.js`.

The only other convention we have in place for folder structure and naming is when we have components
that build on top of existing components, but are **only** used on specific pages in our application. If 
for instance, our `profile` page needs extra functionality we will create a folder in lowercase to 
distinguish the different purpose. Lets suppose that we need to extend our generic `Form` to be used on
our `profile` page; We will end up with the following folder structure

```
/src
  /component
    /profile
      /ProfileForm
        index.js
        style.scss 
```

Components made for a specific page of the application follow the same rules for components 
not for specific parts of the application, and are simply nested within a lowercase name folder 
to show display where and how they are used. Note that the name of the Component is the merge of, 
in PascalCase, the page name `profile` and the original component name `Form` to create 
`ProfileForm`.

#### Snabbdom Modules `src/module`

Custom [snabbdom modules](https://github.com/paldepind/snabbdom#modules-documentation) are created in the `module/` subfolder. 
Modules should be single purpose and are used to allow declarative and reusable usage of imperative 
APIs that affect the DOM such as animations. As only 1 custom snabbdom module has been created for our 
project to date, no hard conventions have been come to. However, the current snabbdom module file is named after 
the 3rd party module it wraps. For example: a snabbdom module that helps with animations might be 
located in a file at `module/animations.js`.

#### Application Pages / Routes `src/page`

**main.js** `src/page/main.js`

The file at `src/page/main.js` is the main entry point to our application that is loaded by `app.js`
which holds the top-level application logic. It sets up things like routing and things that affect 
all other pages such as global redirects for things like (un)authentication. 

All other folders and filenames should explicitly reflect the routes that they represent and are 
triggered on. If you have a nested route `/profile/manage/desribe` the file structure should be 
 
```
/src
  /page
    main.js
    /Profile
      index.js
      styles.scss
      /Manage
        index.js
        /Desribe
          index.js // I will be matched
```

Each level of routing should have a folder containing a `index.js` file which is matched at the folder
name plus `/` (e.g. `profile/ === Profile/index.js`). All pages should also be components and should 
follow the same conventions outlined for [Components](#components-srccomponent).

#### Utility Functions `src/util`

Functions that are generic and reusable across many places are located in the `util` subfolder.
No hard conventions have been formed around this, and many of the functions tend to live within 
`util/index.js`. These functions should be reusable, and as clearly named as possible. It is mostly left
to the developers best judgement to where it should be placed. It's helpful to group like functions
together, and if many similar functions exist it is helpful to refactor them into a single file named
around the functionality they extend or help with. For example if many utility functions are created 
to work with `most.js` it could be helpful to create a file named `util/most.js` to make them easier to 
find in the future and for other developers.

**Component Utilities**

```haskell
ComponentUtility :: Component -> Component
```

This type signature is very common across the Sparks.Network application, and is very useful.
It's often used for `Fetch()` functions which add `Sources` to be passed in to another Component.

```js
function fetch (Component) {
  return function (sources) {
    const extraSource$ = ...
    return Component({ ...sources, extraSource$ })
  }
}
```

It is also very useful for augmenting behaviours of a component. Like making a component clickable 

```js
function clickable (Component) {
  return function ClickableComponent (sources) {
    const click$ = sources.DOM.select('.clickable').events('click')
    const component = Component(sources)
    const DOM = component.DOM.map(view => 
      div('.clickable', {}, [
        view
      ])
    )
    
    return { ...component, DOM, click$ }
  }
}
```

These functions are also very composable

```js
const augment = compose(isolate, fetch, clickable)
const component = augment(Component)(sources)
```

## Vendor/Outside Code `vendor/`
--- 

Adding lots of outside vendor code is not recommended, and should be added after 
discussion with other developers to ensure that it is actually contributing a benefit to the project.
Restricting outside code helps to slim down the overall file size our clients are required to download, 
which is extremely important for our mobile users. 

All outside code that needs to be manually exported (not in node_modules) should exist within the 
`vendor/` folder at the top level. The subfolders should simply be named after the project that you 
are adding.

## End to End Tests / Integration Tests `e2e/`
---

All end to end tests are located at the top-level `e2e` folder. The tests follow the same structuring as 
`src/page` as much as possible and as it makes sense. Naming of files should represent the page or feature that is being tested.

## Deployment Files `dist/`
---
Files that do not require a build step and need to be deployed are placed inside of the top level 
`dist/` folder to be uploaded to staging and/or production servers.

### Credits
Originally written by Tylor Steinberger (@TylorS) for Sparks.Network.

