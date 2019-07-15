# Rectangle

```ts
/**
 * @desc The type of rectangle options. (The explanation of these
 * properties can be found in the definition of the `Rectangle` class.)
 */
type RectangleOptions = ShapeOptions & Partial<{
    width: number;
    height: number;
    radius: number;
}>;

/**
 * @desc The class of rectangles.
 */
class Rectangle extends Shape implements Renderable {

    /**
     * @desc The defaults of rectangle options.
     */
    static defaults: RectangleOptions;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: Readonly<RectangleOptions>);

    /**
     * @desc The width of the rectangle.
     */
    width: number;

    /**
     * @desc The height of the rectangle.
     */
    height: number;

    /**
     * @desc The radius of the rectangle.
     */
    radius: number;

    /**
     * @desc Update the width and height of the rectangle.
     */
    updateSize(width: number, height: number): void;

}
```
