# Bounds

```ts
/**
 * @desc The class for objects that describe the bounds.
 */
class Bounds {
    /**
     * @desc The top of the bounds.
     */
    top: number;
    /**
     * @desc The right of the bounds.
     */
    right: number;
    /**
     * @desc The bottom of the bounds.
     */
    bottom: number;
    /**
     * @desc The left of the bounds.
     */
    left: number;
    /**
     * @desc The width of the bounds.
     */
    get width(): number;
    /**
     * @desc The height of the bounds.
     */
    get height(): number;
    /**
     * @desc Move the bounds by (deltaX, deltaY).
     */
    move(deltaX: number, deltaY: number): void;
    /**
     * @desc Move the bounds according to `vector`.
     * @param vector A vector-like object that describes how to move the bounds.
     * @param scale If provided, scale `vector` by this before moving.
     */
    moveVector(vector: VectorLike, scale?: number): void;
    /**
     * @desc Extend the bounds by `delta`.
     */
    grow(delta: number): void;
    /**
     * @desc Tell whether the bounds overlaps another bounds.
     * @returns `true` if the bounds overlaps another; `false` otherwise.
     */
    overlaps(bounds: Bounds): boolean;
    /**
     * @desc Update the bounds according to the given vertices.
     * @param vertices An array of vector-like objects describing the vertices.
     */
    updateVertices(vertices: ReadonlyArray<VectorLike>): void;
    /**
     * @desc Update the bounds to exactly contain every bounds in the given array.
     * @param boundsArray An array of bounds to contain.
     */
    updateBounds(boundsArray: ReadonlyArray<Bounds>): void;
}
```
