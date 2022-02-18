# CanvasEngine

```ts
/**
 * Type of options of canvas engines.
 */
type CanvasEngineOptions<Events extends CanvasNodeEvents> = (CanvasRootOptions<Events> & Partial<{
    /**
     * The resizer options.
     * @default
     * ```js
     * {
     *     width: this.renderer.width,
     *     height: this.renderer.height,
     *     target: this.renderer.canvas,
     *     sizing: HR.Sizing.contain,
     *     callback: this.onResize,
     * }
     * ```
     */
    resizerOptions: ResizerOptions;
}>);

/**
 * Class of canvas engines.
 */
class CanvasEngine<Events extends CanvasNodeEvents = CanvasNodeEvents> extends CanvasRoot<Events> {

    /**
     * Constructor of {@link CanvasEngine}.
     */
    constructor(options?: CanvasEngineOptions<Events>);

    /**
     * The resizer in use.
     */
    readonly resizer: Resizer;

    /**
     * Current scene.
     */
    currentScene: SceneNode | null;

    /**
     * Resize callback.
     * (Remember to invoke this in your implemention
     * of `resizer.callback` if you have one.)
     */
    onResize(result: SizingOutput): void;

    /**
     * Enter specific scene.
     * (Pass `null` to exit current scene
     * without entering another scene.)
     * @returns Whether the scene change is successful.
     */
    enter(nextScene: SceneNode | null): boolean;
}
```
