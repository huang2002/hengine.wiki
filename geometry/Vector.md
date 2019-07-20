# Vector

```ts
/**
 * @desc The type that stands for vector-like objects.
 */
interface VectorLike {
    x: number;
    y: number;
}

/**
 * @desc The vector class.
 */
class Vector {

    /**
     * @desc Create a vector (x, y).
     */
    static of(x: number, y: number): Vector;

    /**
     * @desc Create a vector from a vector-like object.
     */
    static from(vectorLike: VectorLike): Vector;

    /**
     * @desc Plus the vectors and returns the result.
     * @param vectors An array of vector-like objects to plus.
     * @returns A new vector that stands for the result.
     */
    static plus(vectors: VectorLike[]): Vector;

    /**
     * @desc Get the average vector of the vectors.
     * @param vectors An array of vector-like objects.
     * @returns A new vector that stands for the result.
     */
    static mean(vectors: VectorLike[]): Vector;

    /**
     * @desc Get the dot product of `vector1` and `vector2`.
     */
    static dot(vector1: VectorLike, vector2: VectorLike): number;

    /**
     * @desc Get the vector product of `vector1` and `vector2`.
     */
    static cross(vector1: VectorLike, vector2: VectorLike): number;

    /**
     * @desc Get the difference between `vector1` and `vector2`.
     */
    static minus(vector1: VectorLike, vector2: VectorLike): Vector;

    /**
     * @desc Get the projection of `sourceVector` on `directionVector`.
     */
    static project(sourceVector: VectorLike, directionVector: Vector): number;

    /**
     * @desc Get the projection vector of `sourceVector` on `directionVector`.
     */
    static projectVector(sourceVector: VectorLike, directionVector: Vector): Vector;

    /**
     * @desc Get the distance between `vector1` and `vector2`.
     */
    static distance(vector1: VectorLike, vector2: VectorLike): number;

    /**
     * @desc Distribute `vector0` to `vector1` and `vector2` according to `k1` and `k2`.
     * @param vector0 The vector to distribute.
     * @param vector1 A vector-like object.
     * @param vector2 Another vector-like object.
     * @param k1 The weight of the distribution to `vector1`.
     * @param k2 The weight of the distribution to `vector2`.
     * @param scale An optional parameter that scales the distribution.
     * @example
     * ```ts
     * const v0 = Vector.of(100, -100), // v0 = (100, -100)
     *     v1 = new Vector(), // v1 = (0, 0)
     *     v2 = new Vector(); // v2 = (0, 0)
     * Vector.distribute(v0, v1, v2, 1, 3, 2);
     * console.log(v1); // (50, -50)
     * console.log(v2); // (150, -150)
     * ```
     */
    static distribute(
        vector0: VectorLike, vector1: VectorLike, vector2: VectorLike,
        k1: number, k2: number, scale?: number
    ): void;

    /**
     * @desc Create a random and normalized vector.
     * @param startAngle The start angle in radian. (Default: 0)
     * @param endAngle The end angle in radian. (Default: 2pi)
     */
    static random(startAngle?: number, endAngle?: number): Vector;

    /**
     * @desc The constructor which accepts optional components.
     * @param x The x component.
     * @param y The y component.
     */
    constructor(x?: number, y?: number);

    /**
     * @desc The x component.
     */
    x: number;

    /**
     * @desc The y component.
     */
    y: number;

    /**
     * @desc Get a cloned version of the vector.
     */
    clone(): Vector;

    /**
     * @desc Set the components of the vector.
     */
    set(x: number, y: number): this;

    /**
     * @desc Set the vector with another vector and maybe scale it.
     */
    setVector(vector: VectorLike, scale?: number): this;

    /**
     * @desc Set the vector to (0, 0).
     */
    reset(): this;

    /**
     * @desc Get the norm of the vector.
     */
    getNorm(): number;

    /**
     * @desc Set the norm of the vector.
     * (Nothing will happen if the current norm of the vector is zero.)
     */
    setNorm(norm: number): this;

    /**
     * @desc Add (dx, dy) to the vector.
     */
    plus(dx: number, dy: number): this;

    /**
     * @desc Add `vector` to the vector and maybe scale that vector before adding.
     */
    plusVector(vector: VectorLike, scale?: number): this;

    /**
     * @desc Subtract (dx, dy) from the vector.
     */
    minus(dx: number, dy: number): this;

    /**
     * @desc Subtract `vector` from the vector and maybe scale that vector before subtracting.
     */
    minusVector(vector: VectorLike, scale?: number): this;

    /**
     * @desc Scale the vector.
     * @param scaleX The scale in x axis.
     * @param scaleY The scale in y axis. (Default: `scaleX`)
     * @param origin The scaling origin. (Default: (0, 0))
     */
    scale(scaleX: number, scaleY?: number, origin?: VectorLike): this;

    /**
     * @desc Shrink the vector.
     * @param shrinkX The shrinkage in x axis.
     * @param shrinkY The shrinkage in y axis. (Default: `shrinkX`)
     * @param origin The shrinking origin. (Default: (0, 0))
     */
    shrink(shrinkX: number, shrinkY?: number, origin?: VectorLike): this;

    /**
     * @desc Add `delta` to the norm of the vector.
     * (Nothing will happen if the current norm of the vector is zero.)
     */
    grow(delta: number): this;

    /**
     * @desc Rotate the vector by `radian`.
     * @param radian The rotation in radian.
     * @param origin The rotating origin. (Default: (0, 0))
     */
    rotate(radian: number, origin?: VectorLike): this;

    /**
     * @desc Get the angle of the vector (in radian). (from 0 to 2pi)
     */
    getAngle(): number;

    /**
     * @desc Rotate the vector by half pi.
     * @param clockwise Turn it clockwisely if `true`; anticlockwisely otherwise.
     */
    turn(clockwise?: boolean): this;

    /**
     * @desc Reverse the vector.
     */
    reverse(): this;

    /**
     * @desc Normalize the vector.
     */
    normalize(): this;

    /**
     * @desc Tell whether the components of the vector are all zero.
     */
    isZero(): boolean;

    /**
     * @desc Get the string form of the vector.
     * @param fractionDigits The number of fraction digits to preserve.
     */
    toString(fractionDigits?: number): string;

}
```
