# Collision

```ts
/**
 * @desc The type of collision results.
 */
type CollisionResult = Readonly<{

    /**
     * @desc The overlap of the given bodies.
     */
    overlap: number;

    /**
     * @desc The overlap vector of the given bodies. (Points to the second given body.)
     */
    overlapVector: Vector;

}>;

/**
 * @desc The type of collision information.
 */
type CollisionInfo = CollisionResult & Readonly<{

    /**
     * @desc The first body.
     */
    body1: Body;

    /**
     * @desc The second body.
     */
    body2: Body;

    /**
     * @desc The edge vector of the collision.
     */
    edgeVector: Vector | null;

    /**
     * @desc The relative velocity when the bodies collide with each other.
     */
    relativeVelocity: Vector;

}>;

/**
 * @desc The type of collision checkers that detect collisions.
 * @returns A collision information object if the given bodies collide
 * with each other; `null` otherwise.
 */
type CollisionChecker = (body1: BodyLike, body2: BodyLike) => CollisionResult | null;

/**
 * @desc This namespace contains some methods to deal with collision detection
 * and some collision checkers.
 */
namespace Collision {

    /**
     * @desc Check and handle the collisions between the bodies.
     */
    function check(bodies: Body[], checker: CollisionChecker): void;

    /**
     * @desc Find the collisions between the bodies.
     */
    function find(bodies: Body[], checker: CollisionChecker): CollisionInfo[];

    /**
     * @desc This namespace contains some built-in collision checkers.
     */
    namespace Checker {

        /**
         * @desc Check collision using the AABB box model.
         * (Use the bounds of the bodies internally.)
         */
        const AABB: CollisionChecker;

        /**
         * @desc Check collision using the SAT(Separating Axis Theorem).
         */
        const SAT: CollisionChecker;

        /**
         * @desc Check collision by comparing the distance between given bodies
         * and the sum of their radiuses.
         */
        const Distance: CollisionChecker;

        /**
         * @desc Check collision using `AABB` or `SAT` depending
         * on the `isCircle` properties on given bodies.
         */
        const Smart: CollisionChecker;

    }

}
```
