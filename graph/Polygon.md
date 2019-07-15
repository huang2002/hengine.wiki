# Polygon

```ts
/**
 * @desc The type of polygon options. (The explanation of these
 * properties can be found in the definition of the `Polygon` class.)
 */
type PolygonOptions = ShapeOptions & Partial<{
    vertices: ReadonlyArray<Vector>;
    clockwise: boolean;
    adjustment: boolean;
}>;

/**
 * @desc The class of polygons.
 */
class Polygon extends Shape implements Renderable {

    /**
     * @desc The defaults of polygon options.
     */
    static defaults: PolygonOptions;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: Readonly<PolygonOptions>);

    /**
     * @desc The vertices of the polygon.
     */
    vertices: ReadonlyArray<Vector>;

    /**
     * @desc Whether the vertices are aligned clockwisely.
     */
    clockwise: boolean;

    /**
     * @desc Whether to align the vertices around their gravity center.
     */
    adjustment: boolean;

    /**
     * @desc Update the vertices.
     */
    updateVertices(vertices?: ReadonlyArray<Vector>): this;

}
```
