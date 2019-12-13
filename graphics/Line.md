# Line

```ts
/**
 * @desc The type of line options. (The explanation of these
 * properties can be found in the definition of the `Line` class.)
 */
type LineOptions = ShapeOptions & Partial<{
    start: Vector;
    end: Vector;
}>;

/**
 * @desc The class of lines.
 */
class Line extends Shape implements Renderable {

    /**
     * @desc The defaults of line options.
     */
    static defaults: LineOptions;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: Readonly<LineOptions>);

    /**
     * @desc The start position of the line.
     */
    readonly start: Vector;

    /**
     * @desc The end position of the line.
     */
    readonly end: Vector;

    /**
     * @desc Update the start position and the end position of the line.
     */
    updateVertices(start?: Vector, end?: Vector): void;

}
```
