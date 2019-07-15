# Layer

```ts
/**
 * @desc The type of layer options. (The explanation of these
 * properties can be found in the definition of the `Layer` class.)
 */
type LayerOptions = Partial<{
    active: boolean;
    offset: Vector;
    width: number;
    height: number;
    ratio: number;
    origin: Vector;
    background: RenderingStyle | null;
    objects: SceneObject[];
}>;

/**
 * @desc The class of layers.
 */
class Layer implements Renderable, RendererLike {

    /**
     * @desc The defaults of layer options.
     */
    static defaults: LayerOptions;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: LayerOptions);

    /**
     * @desc The canvas used by the layer.
     */
    readonly canvas: HTMLCanvasElement;

    /**
     * @desc The rendering context used by the layer.
     */
    readonly context: CanvasRenderingContext2D;

    /**
     * @desc The width of the layer.
     */
    readonly width: number;

    /**
     * @desc The height of the layer.
     */
    readonly height: number;

    /**
     * @desc The ratio of the layer.
     */
    readonly ratio: number;

    /**
     * @desc The x position of the origin of the layer.
     */
    readonly originX: number;

    /**
     * @desc The y position of the origin of the layer.
     */
    readonly originY: number;

    /**
     * @desc Whether the objects in layer need updating.
     */
    active: boolean;

    /**
     * @desc The offset of the layer.
     */
    offset: Vector;

    /**
     * @desc The origin of the layer in percent.
     */
    origin: Vector;

    /**
     * @desc The background of the layer.
     */
    background: RenderingStyle | null;

    /**
     * @desc The objects in the layer.
     */
    objects: SceneObject[];

    /**
     * @desc Whether the layer needs rerendering now.
     */
    expired: boolean;

    /**
     * @desc Resize the layer.
     */
    resize(width: number, height: number, ratio?: number): void;

    /**
     * @desc Made a rerendering request to the layer.
     * @param immediate Whether to rerender immediately.
     */
    cache(immediate?: boolean): void;

    /**
     * @desc Fill the layer with the given color if it is not null; otherwise, clear it.
     */
    fill(color: RenderingStyle | null): void;

    /**
     * @desc Update the layer.
     * @param timeScale The time scale.
     */
    update(timeScale: number): void;

    /**
     * @desc Render the layer.
     */
    render(renderer: RendererLike): void;

}
```
