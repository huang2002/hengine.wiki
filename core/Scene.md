# Scene

```ts
/**
 * @desc The type of scene effect.
 */
interface SceneEffect {

    /**
     * @desc Whether the effect should be updated after others.
     */
    defer?: boolean;

    /**
     * @desc Update the effect.
     */
    update(timeScale: number): void;

}

/**
 * @desc The type of scene objects.
 */
type SceneObject = Body | (Renderable & Partial<SceneEffect>);

/**
 * @desc The type of scene options. (The explanation of these
 * properties can be found in the definition of the `Scene` class.)
 */
type SceneOptions = Partial<{
    delay: number;
    fps: number;
    timeScale: number;
    background: RenderingStyle | null;
    clean: boolean;
    camera: Camera | null;
    pointer: Pointer | null;
    objects: SceneObject[];
    attachments: SceneObject[];
    effects: SceneEffect[];
    collisionChecker: CollisionChecker | null;
    pointerChecker: CollisionChecker | null;
    pointerConstraint: Constraint | null;
}>;

/**
 * @desc The events of scenes.
 */
interface SceneEvents {

    /**
     * @desc Emits after the scene is entered.
     */
    enter: [];

    /**
     * @desc Emits before the scene updates.
     */
    willUpdate: number;

    /**
     * @desc Emits after the scene updates.
     */
    didUpdate: number;

    /**
     * @desc Emits before the scene renders.
     */
    willRender: Renderer;

    /**
     * @desc Emits after the scene renders.
     */
    didRender: Renderer;

    /**
     * @desc Emits after the scene is exited.
     */
    exit: [];

}

/**
 * @desc The class of scenes.
 */
class Scene extends EventEmitter<SceneEvents> {

    /**
     * @desc The defaults of scene options.
     */
    static defaults: SceneOptions;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: SceneOptions);

    /**
     * @desc Whether the scene is now active.
     */
    active: boolean;

    /**
     * @desc The update delay of the scene.
     */
    delay: number;

    /**
     * @desc The time scale on the scene.
     */
    timeScale: number;

    /**
     * @desc The background of the scene. (Transparent if it is null.)
     */
    background: RenderingStyle | null;

    /**
     * @desc Whether to clear the canvas before rendering.
     */
    clean: boolean;

    /**
     * @desc The objects of the scene. (Will be rendered on background.)
     */
    objects: SceneObject[];

    /**
     * @desc The attachments of the scene. (Will be rendered on `objects`.)
     */
    attachments: SceneObject[];

    /**
     * @desc The effects of the scene. (Will be only updated.)
     */
    effects: SceneEffect[];

    /**
     * @desc The collision checker to use. (No collision detection if it is null.)
     */
    collisionChecker: CollisionChecker | null;

    /**
     * @desc The interaction checker to use. (No interaction detection if it is null.)
     */
    pointerChecker: CollisionChecker | null;

    /**
     * @desc The pointer constraint to use.
     */
    pointerConstraint: Constraint | null;

    /**
     * @desc The fps value of the scene. (Reflects the `delay` property.)
     */
    fps: number;

    /**
     * @desc The camera of the scene.
     */
    camera: Camera | null;

    /**
     * @desc The pointer to use.
     */
    pointer: Pointer | null;

    /**
     * @desc Add an object to the scene.
     */
    add(object: SceneObject): this;

    /**
     * @desc Remove an object from the scene.
     */
    remove(object: SceneObject): this;

    /**
     * @desc Attach an object to the scene.
     */
    attach(object: SceneObject): this;

    /**
     * @desc Detach an object from the scene.
     */
    detach(object: SceneObject): this;

    /**
     * @desc Use an effect.
     */
    use(effect: SceneEffect): this;

    /**
     * @desc Disuse an effect.
     */
    disuse(effect: SceneEffect): this;

    /**
     * @desc Add a transition effect to the scene. (The transition will be
     * automatically removed when it ends; using `Transition.pool` internally.)
     */
    animate(options: TransitionOptions): Transition;

    /**
     * @desc Get the focus of the pointer. (Use `filter` to filter the candidates if provided.)
     */
    getFocus(filter?: Utils.Callback<void, Body, any>): Body | null;

    /**
     * @desc Set the dragging target if `target` is not null;
     *  otherwise, clear dragging.
     */
    drag(target: Body | null): void;

    /**
     * @desc Update the scene.
     * @param timeScale The time scale. (Typically calculated by a timer.)
     */
    update(timeScale: number): void;

    /**
     * @desc Render the scene.
     */
    render(renderer: Renderer): void;

}
```
