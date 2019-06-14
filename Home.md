# Documents for `hengine`

`hengine` is a 2D game engine for javascript/typescript. The bundled files can be found in the `dist` directory, including `hengine.js`(an ES module file), `hengine.umd.js`(a UMD module file) and their minified versions(`hengine.min.js`&`hengine.umd.min.js`).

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

## API Reference

You can import these if you use the ES module; or, if you use the UMD module, access them via the `HE` global.

(TBC)
