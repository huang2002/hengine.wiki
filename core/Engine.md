# Engine

```ts
/**
 * @desc The type of engine options. (The explanation of these
 * properties can be found in the definition of the `Engine` class.)
 */
type EngineOptions = Partial<{
    timer: Timer;
    renderer: Renderer;
    pointer: Pointer;
    inspector: Inspector | null;
    baseTime: number;
    maxTimeScale: number;
    currentScene: Scene | null;
    rerenderOnResize: boolean;
    restoration: boolean;
}>;

/**
 * @desc The events of engines.
 */
interface EngineEvents {

    /**
     * @desc Emits before the engine updates current scene.
     */
    willUpdate: number;

    /**
     * @desc Emits after the engine updates current scene.
     */
    didUpdate: number;

    /**
     * @desc Emits before the engine renders current scene.
     */
    willRender: Renderer;

    /**
     * @desc Emits after the engine renders current scene.
     */
    didRender: Renderer;

}

/**
 * @desc The class of engines.
 */
class Engine extends EventEmitter<EngineEvents> {

    /**
     * @desc The defaults of engine options.
     */
    static defaults: EngineOptions;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: Readonly<EngineOptions>);

    /**
     * @desc The timer to use.
     */
    timer: Timer;

    /**
     * @desc The renderer to use.
     */
    renderer: Renderer;

    /**
     * @desc The pointer to use.
     */
    pointer: Pointer;

    /**
     * @desc The inspector to use.
     */
    inspector: Inspector | null;

    /**
     * @desc The base time used to calculate `timeScale`. (`timeScale = deltaTime / baseTime`)
     */
    baseTime: number;

    /**
     * @desc The maximum time scale. (If the time scale of some frame
     * is bigger than this value, the frame will be jumped.)
     */
    maxTimeScale: number;

    /**
     * @desc The current scene instance.
     */
    currentScene: Scene | null;

    /**
     * @desc Whether to rerender after resizing.
     */
    rerenderOnResize: boolean;

    /**
     * @desc Whether to save the rendering context state before rendering
     * and restore it after rendering.
     */
    restoration: boolean;

    /**
     * @desc Create a scene and provide some defaults to it according to the engine.
     */
    createScene(options?: SceneOptions): Scene;

    /**
     * @desc Exit the current scene and then enter the given scene if it is not null.
     */
    enter(scene: Scene | null): void;

    /**
     * @desc Update the engine once.
     * @param deltaTime The delta time since last tick.
     */
    tick(deltaTime: number): void;

}
```
