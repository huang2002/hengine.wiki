# Camera

```ts
/**
 * @desc The type of camera options. (The explanation of these
 * properties can be found in the definition of the `Camera` class.)
 */
type CameraOptions = Partial<{
    position: Vector;
    scale: Vector;
    rotation: number;
}>;

/**
 * @desc The class of cameras.
 */
class Camera {

    /**
     * @desc The defaults of camera options.
     */
    static defaults: CameraOptions;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: CameraOptions);

    /**
     * @desc The position of the camera.
     */
    position: Vector;

    /**
     * @desc The scale of the camera.
     */
    scale: Vector;

    /**
     * @desc The rotation of the camera.
     */
    rotation: number;

    /**
     * @desc Apply the camera transform to the given context.
     */
    applyTo(context: CanvasRenderingContext2D): void;

    /**
     * @desc Remove the camera transform from the given context.
     */
    restore(context: CanvasRenderingContext2D): void;

    /**
     * @desc Convert a global position into one in the view.
     */
    toViewPosition(position: VectorLike): Vector;

    /**
     * @desc Convert a view position into a global one.
     */
    toGlobalPosition(position: VectorLike): Vector;

}
```
