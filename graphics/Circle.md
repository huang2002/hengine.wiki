# Circle

```ts
/**
 * @desc The type of circle options which is the same as `ShapeOptions`
 * except that the `isCircle` property is not needed.
 */
type CircleOptions = Omit<ShapeOptions, 'isCircle'>;

/**
 * @desc The class of circles.
 */
class Circle extends Shape implements Renderable {

    /**
     * @desc The defaults of circle options.
     */
    static defaults: CircleOptions;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: Readonly<CircleOptions>);

    /**
     * @desc The radius of the circle.
     */
    radius: number;

    /**
     * @desc Update the radius.
     */
    updateRadius(radius?: number): void;

}
```
