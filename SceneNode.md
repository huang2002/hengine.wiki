# SceneNode

```ts
/**
 * Data type of `enter` events on scene nodes.
 */
interface SceneNodeEnterEventData {
    currentScene: SceneNode<any> | null;
}

/**
 * Emits on entering a scene. (stoppable & cancelable)
 */
type SceneNodeEnterEvent = Event<'enter', SceneNodeEnterEventData>;

/**
 * Data type of `exit` events on scene nodes.
 */
interface SceneNodeExitEventData {
    nextScene: SceneNode<any> | null;
}

/**
 * Emits on exiting a scene. (stoppable & cancelable)
 */
type SceneNodeExitEvent = Event<'exit', SceneNodeExitEventData>;

/**
 * Event map of {@link SceneNode}.
 */
interface SceneNodeEvents extends CanvasNodeEvents {
    enter: SceneNodeEnterEvent;
    exit: SceneNodeExitEvent;
}

/**
 * Type of options of {@link SceneNode}.
 */
type SceneNodeOptions<Events extends SceneNodeEvents> = (CanvasNodeOptions<Events> & Partial<{
    /**
     * @override CanvasNodeOptions.stretch
     * @default 1
     */
    stretch: number;
    /**
     * @override CanvasNodeOptions.penetrable
     * @default true
     */
    penetrable: boolean;
}>);

/**
 * Class of scene nodes.
 */
class SceneNode<Events extends SceneNodeEvents = SceneNodeEvents> extends CanvasNode<Events> {

    /**
     * Constructor of {@link SceneNode}.
     */
    constructor(options?: SceneNodeOptions<Events>);

    /**
     * @override CanvasNodeOptions.penetrable
     * @default true
     */
    penetrable: boolean;
}
```
