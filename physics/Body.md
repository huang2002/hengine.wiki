# Body

```ts
/**
 * @desc The type of projection objects.
 */
interface Projection {
    min: number;
    max: number;
}

/**
 * @desc The type of body-like objects. (The explanation of these
 * properties can be found in the definition of the `Body` class.)
 */
interface BodyLike {
    isCircle: boolean;
    radius: number;
    position: Vector;
    bounds: Bounds;
    normals: ReadonlyArray<Vector>;
    getClosest(target: VectorLike): Vector;
    project(direction: Vector): Projection;
}

/**
 * @desc The type of body options. (The explanation of these
 * properties can be found in the definition of the `Body` class.)
 */
type BodyOptions = Partial<{
    tag: CategoryTag;
    category: number;
    collisionFilter: number;
    sensorFilter: number;
    isCircle: boolean;
    active: boolean;
    interactive: boolean;
    draggable: boolean;
    defer: boolean;
    position: Vector;
    acceleration: Vector;
    velocity: Vector;
    maxSpeed: number;
    angularSpeed: number;
    maxAngularSpeed: number;
    gravity: Vector | null;
    density: number;
    mass: number;
    stiffness: number;
    slop: number;
    elasticity: number;
    friction: number;
    staticFriction: number;
    airFriction: number;
    scaleX: number;
    scaleY: number;
    rotation: number;
    fixRotation: boolean;
    radius: number;
}>;

/**
 * @desc The events of body objects.
 */
interface BodyEvents {

    /**
     * @desc Emits before updating the body.
     * @param timeScale The time scale.
     */
    willUpdate: number;

    /**
     * @desc Emits after updating the body.
     * @param timeScale The time scale.
     */
    didUpdate: number;

    /**
     * @desc Emits after body is collided with another body.
     * @param body The body that collides with this body.
     * @param collisionInfo THe information of the collision.
     */
    collision: [Body, CollisionInfo];

    /**
     * @desc Emits after the body is clicked.
     */
    click: PointerEventParameters;

    /**
     * @desc Emits after dragging the body starts. (No arguments
     * if the event is not triggered by a pointer.)
     */
    dragStart: PointerEventParameters | [];

    /**
     * @desc Emits after dragging the body ends. (No arguments
     * if the event is not triggered by a pointer.)
     */
    dragEnd: PointerEventParameters | [];

}

/**
 * @desc The class of body objects representing rigid bodies.
 */
abstract class Body extends EventEmitter<BodyEvents> implements BodyLike, Renderable {

    /**
     * @desc The precision of normal vectors. (used internally)
     */
    static normalPrecision: number;

    /**
     * @desc The maximum speed that a static body can have. That is,
     * a body have a larger speed will be considered nonstatic.
     */
    static maxStaticSpeed: number;

    /**
     * @desc The defaults of body options.
     */
    static defaults: BodyOptions;

    /**
     * @desc The constructor which accepts an optional option object.
     * (The options will be merged with the defaults.)
     */
    constructor(options?: Readonly<BodyOptions>);

    /**
     * @desc The tag of the body.
     */
    readonly tag: CategoryTag;

    /**
     * @desc The category of the body. (Will match the tag if it is given.)
     */
    readonly category: number;

    /**
     * @desc The bounds of the body.
     */
    readonly bounds: Bounds;

    /**
     * @desc The area of the body. (Should be calculated internally
     * instead of set manually.)
     */
    readonly area: number;

    /**
     * @desc The normals of the body. (Should be calculated internally
     * instead of set manually.)
     */
    readonly normals: ReadonlyArray<Vector>;

    /**
     * @desc The scale of the body in x axis. (Should be updated
     * via `setScale()`, `scale()` or `shrink()`.)
     */
    readonly scaleX: number;

    /**
     * @desc The scale of the body in y axis. (Should be updated
     * via `setScale()`, `scale()` or `shrink()`.)
     */
    readonly scaleY: number;

    /**
     * @desc The rotation of the body. (Should be updated via
     * `setRotation()` or `rotate()`.)
     */
    readonly rotation: number;

    /**
     * @desc The density of the body. (Should be updated via `setDensity()`.)
     */
    readonly density: number;

    /**
     * @desc The mass of the body. (Should be updated via `setMass()`.)
     */
    readonly mass: number;

    /**
     * @desc Whether the body is now static. (Will be updated internally.)
     */
    readonly isStatic: boolean;

    /**
     * @desc The speed of the body. (Will be updated internally.)
     */
    readonly speed: number;

    /**
     * @desc A set saving the contacted bodies. (Will be updated internally.)
     */
    readonly contact: Set<Body>;

    /**
     * @desc Whether the body can move.
     */
    active: boolean;

    /**
     * @desc Whether the body can be interacted with.
     */
    interactive: boolean;

    /**
     * @desc Whether the body can be dragged.
     */
    draggable: boolean;

    /**
     * @desc A filter that tells what bodies can be collided with this body.
     */
    collisionFilter: number;

    /**
     * @desc A filter that tells what bodies that this body should
     * act like a sensor when collided with.
     */
    sensorFilter: number;

    /**
     * @desc Whether the body should be treated as a circle.
     */
    isCircle: boolean;

    /**
     * @desc Whether the body should be updated after other bodies' updating.
     */
    defer: boolean;

    /**
     * @desc The position of the body.
     */
    position: Vector;

    /**
     * @desc The acceleration of the body.
     */
    acceleration: Vector;

    /**
     * @desc The velocity of the body.
     */
    velocity: Vector;

    /**
     * @desc The max speed of the body.
     */
    maxSpeed: number;

    /**
     * @desc The angular speed of the body.
     */
    angularSpeed: number;

    /**
     * @desc The maximum angular speed of the body.
     */
    maxAngularSpeed: number;

    /**
     * @desc The gravity effect of the body. (`null` means no gravity.)
     */
    gravity: Vector | null;

    /**
     * @desc The stiffness of the body.
     */
    stiffness: number;

    /**
     * @desc The slop of the body.
     */
    slop: number;

    /**
     * @desc The elasticity of the body.
     */
    elasticity: number;

    /**
     * @desc The friction coefficient of the body.
     */
    friction: number;

    /**
     * @desc The static friction coefficient of the body.
     */
    staticFriction: number;

    /**
     * @desc The air friction coefficient of the body.
     */
    airFriction: number;

    /**
     * @desc The fix rotation of the body.
     */
    fixRotation: boolean;

    /**
     * @desc The radius of the body.
     */
    radius: number;

    /**
     * @desc The impulse of the body.
     */
    impulse: Vector;

    /**
     * @desc Same to `position.x`, but will also update the bounds.
     */
    x: number;

    /**
     * @desc Same to `position.y`, but will also update the bounds.
     */
    y: number;

    /**
     * @desc Set the density of the body and update its mass.
     */
    setDensity(density: number): this;

    /**
     * @desc Set the mass of the body and update its density.
     */
    setMass(mass: number): this;

    /**
     * @desc An internal method for setting the area of the body.
     */
    protected _setArea(area: number): void;

    /**
     * @desc Set the `active` property of the body. (Default: `true`)
     */
    activate(active?: boolean): this;

    /**
     * @desc An optional internal hook triggered while scaling.
     */
    protected _scale?(scaleX: number, scaleY: number, origin?: VectorLike): void;

    /**
     * @desc An optional internal hook triggered while rotating.
     */
    protected _rotate?(rotation: number, origin?: VectorLike): void;

    /**
     * @desc Get the vertex that is the closest to the target point.
     */
    abstract getClosest(target: VectorLike): Vector;

    /**
     * @desc Get the projection of the body on the given direction(axis).
     */
    abstract project(direction: Vector): Projection;

    /**
     * @desc Render the body.
     */
    abstract render(renderer: RendererLike): void;

    /**
     * @desc Set the scale of the body.
     * @param scaleX The scale in x axis.
     * @param scaleY The scale in y axis. (Default: `scaleX`)
     */
    setScale(scaleX: number, scaleY?: number): this;

    /**
     * @desc Scale the body.
     * @param scaleX The scale in x axis.
     * @param scaleY The scale in y axis. (Default: `scaleX`)
     * @param origin The optional scaling origin. (Default: (0, 0))
     */
    scale(scaleX: number, scaleY?: number, origin?: VectorLike): this;

    /**
     * @desc Shrink the body.
     * @param shrinkX The shrink in x axis.
     * @param shrinkY The shrink in y axis. (Default: `shrinkX`)
     * @param origin The optional shrinking origin. (Default: (0, 0))
     */
    shrink(shrinkX: number, shrinkY?: number, origin?: VectorLike): this;

    /**
     * @desc Set the rotation of the body.
     * @param rotation The target rotation.
     * @param origin The optional rotating origin. (Default: (0, 0))
     */
    setRotation(rotation: number, origin?: VectorLike): this;

    /**
     * @desc Rotate the body.
     * @param rotation The rotation.
     * @param origin The optional rotating origin. (Default: (0, 0))
     */
    rotate(rotation: number, origin?: VectorLike): this;

    /**
     * @desc Apply a force to the body.
     * @param force A vector-like object representing the force.
     * @param point An optional vector-like object representing the point.
     * (Default: the gravity center of the body)
     */
    applyForce(force: VectorLike, point?: VectorLike): this;

    /**
     * @desc Move the body by (deltaX, deltaY).
     */
    move(deltaX: number, deltaY: number): this;

    /**
     * @desc Move the body according to `vector`.
     * @param vector A vector-like object that describes the movement.
     * @param scale If provided, scale the movement before moving.
     */
    moveVector(vector: VectorLike, scale?: number): this;

    /**
     * @desc Move the body to (x, y).
     */
    moveTo(x: number, y: number): this;

    /**
     * @desc Move the body to the position described by `vector`.
     */
    moveToVector(vector: VectorLike): this;

    /**
     * @desc Update the state of the body.
     * @param timeScale The time scale. (Typically calculated by a timer.)
     */
    update(timeScale: number): void;

}
```
