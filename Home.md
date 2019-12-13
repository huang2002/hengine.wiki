# Documentation for `hengine`

## Introduction

`hengine` is a 2D graphic engine for javascript/typescript.

The bundled files can be found in the `dist` directory, including `hengine.js`(an ES module file), `hengine.umd.js`(a UMD module file) and their minified versions(`hengine.min.js`&`hengine.umd.min.js`).

In addition, the type declaration files are put in the `typings` directory which provide awesome [typescript](https://www.typescriptlang.org/) support.

## Usage

### npm

1. Use npm to install it as a dependency:

    ```bash
    npm install hengine
    ```

2. Import the exports of this lib:

    ```js
    import { /* ... */ } from "hengine";
    // or
    const { /* ... */ } = require("hengine");
    ```

3. Use them in your code.

### CDN

1. Include one of the following script tags in your HTML file:

    via jsdelivr:

    ```html
    <script type="text/javascript" crossorigin="anonymous" src="https://cdn.jsdelivr.net/npm/hengine@latest/dist/hengine.umd.min.js"></script>
    ```

    or via unpkg:

    ```html
    <script type="text/javascript" crossorigin="anonymous" src="https://unpkg.com/hengine@latest/dist/hengine.umd.min.js"></script>
    ```

2. Access the APIs via the `HE` global.

    ```js
    const { /* ... */ } = HE;
    ```

If you want a specified version, just replace `latest` with that in the url. By the way, it is recommended to use a specified version in production.

For more information about these two CDN sites, visit [www.jsdelivr.com](https://www.jsdelivr.com) and [unpkg.com](https://unpkg.com).

### `create-hengine-app`

`create-hengine-app` is an official initializer for `hengine` apps. You can use it to initialize a development environment for your `hengine` app through only one command. Have a try: [`create-hengine-app`](https://github.com/huang2002/create-hengine-app).

## Environment Requirements

`hengine` depends on some features like `Map`, `Set` and `requestAnimationFrame`. So, if you want to use `hengine` in some older environments that don't support them, remember to include a polyfill lib to fix them.

For instance, include [`hpolyfill`](https://github.com/huang2002/hpolyfill) by putting one of the following script tags in your HTML: (It should be put before other script tags.)

```html
<!-- via jsdelivr: -->
<script type="text/javascript" crossorigin="anonymous" src="https://cdn.jsdelivr.net/npm/hpolyfill@latest/dist/index.js"></script>
<!-- or via unpkg: -->
<script type="text/javascript" crossorigin="anonymous" src="https://unpkg.com/hpolyfill@latest/dist/index.js"></script>
```

## API Reference

You can import these if you use the ES module; or, if you use the UMD module, access them via the `HE` global.

### common

- [EventEmitter](EventEmitter)
- [Utils](Utils)

### core

- [Engine](Engine)
- [Inspector](Inspector)
- [Pointer](Pointer)
- [Scene](Scene)
- [Timer](Timer)

### geometry

- [Bounds](Bounds)
- [Vector](Vector)
- [Vertices](Vertices)

### graphics

- [Circle](Circle)
- [Layer](Layer)
- [Line](Line)
- [Paragraph](Paragraph)
- [Polygon](Polygon)
- [Rectangle](Rectangle)
- [Shape](Shape)
- [Sprite](Sprite)
- [Style](Style)
- [Text](Text)

### physics

- [Body](Body)
- [Category](Category)
- [Collision](Collision)
- [Constraint](Constraint)

### renderer

- [Renderer](Renderer)
- [Sizing](Sizing)

### extensions

- [Particles](Particles)
- [Pool](Pool)
- [Timing](Timing)
- [Transition](Transition)
