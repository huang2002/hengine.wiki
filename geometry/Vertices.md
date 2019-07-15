# Vertices

```ts
/**
 * @desc This namespace provides some utils to deal with vertices.
 */
namespace Vertices {

    /**
     * @desc Create an array of vectors from an array of numbers.
     * @param array An array of numbers.
     * @returns An array of vectors.
     * @example
     * ```ts
     * const vertices = Vertices.from([
     *     0, 100,
     *     100, 100,
     *     100, 0
     * ]);
     * console.log(vertices); // [(0, 100), (100, 100), (100, 0)]
     * ```
     */
    function fromArray(array: number[]): Vector[];

    /**
     * @desc Find the vertex that is the closest to the target point.
     * @param target A vector-like object that stands for the target point.
     * @param vertices An array of vector-like objects representing the vertices
     * @returns A vertex in `vertices` that is the closest to the target point.
     */
    function findClosest<T extends VectorLike>(target: VectorLike, vertices: readonly T[]): T;

    /**
     * @desc Create an array representing the vertices of a regular polygon.
     * @param edges The edge count of the regular polygon.
     * @param radius The radius of the regular polygon.
     * @param rotation An optional number the indicates the rotation of the regular polygon.
     * (Default: `-Math.PI / 2`)
     * @returns An array of vectors representing the vertices.
     */
    const createPolygon: Utils.CacheWrapper<
        (this: void, edges: number, radius: number, rotation?: number) => Vector[]
    >;

    /**
     * @desc Create an array representing the vertices of a star.
     * @param angles The angle count of the star.
     * @param innerRadius The inner radius of the star.
     * @param outerRadius The outer radius of the star.
     * @param rotation An optional number the indicates the rotation of the star. (Default: `-Math.PI / 2`)
     * @returns An array of vectors representing the vertices.
     */
    const createStar: Utils.CacheWrapper<
        (this: void, angles: number, innerRadius: number, outerRadius: number, rotation?: number) => Vector[]
    >;

    /**
     * @desc Create an array representing the vertices of a rectangle.
     * @param width The width of the rectangle.
     * @param height The height of the rectangle.
     * @param rotation An optional number the indicates the rotation of the rectangle. (Default: 0)
     * @returns An array of vectors representing the vertices.
     */
    const createRectangle: Utils.CacheWrapper<
        (this: void, width: number, height: number, rotation?: number) => Vector[]
    >;

}
```
