# Renderer

```ts
/**
 * @desc The type of renderable objects.
 */
interface Renderable {

    /**
     * @desc Render the renderable object.
     */
    render(renderer: RendererLike): void;

}

/**
 * @desc The type of renderer-like objects. (The explanation of these properties
 * and methods can be found in the definition of the `Renderer` class.)
 */
interface RendererLike {
    readonly canvas: HTMLCanvasElement;
    readonly context: CanvasRenderingContext2D;
    readonly ratio: number;
    readonly width: number;
    readonly height: number;
    readonly origin: Vector;
    readonly originX: number;
    readonly originY: number;
    fill(color: RenderingStyle | null): void;
}

/**
 * @desc The type of UI vector transform callbacks.
 */
type UIVectorTransform = (renderer: Renderer) => VectorLike;

/**
 * @desc The type of renderer options. (The explanation of these
 * properties can be found in the definition of the `Renderer` class.)
 */
type RendererOptions = Partial<{
    canvas: HTMLCanvasElement;
    settings: CanvasRenderingContext2DSettings;
    width: number;
    height: number;
    margin: number;
    ratio: number;
    origin: Vector;
    parent: Element | null;
    align: boolean;
    sizing: SizingFunction;
    resizeEvents: string[];
    resizeDelay: number;
    restoration: boolean;
}>;

/**
 * @desc The events of renderers.
 */
interface RendererEvents {

    /**
     * @desc Emits after resizing the canvas.
     */
    resize: [];

}

/**
 * @desc The class of renderers.
 */
class Renderer extends EventEmitter<RendererEvents> implements RendererLike {

    /**
     * @desc The defaults of renderer options.
     */
    static defaults: RendererOptions;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: Readonly<RendererOptions>);

    /**
     * @desc The canvas element of the renderer.
     */
    readonly canvas: HTMLCanvasElement;

    /**
     * @desc The canvas rendering context of the renderer.
     */
    readonly context: CanvasRenderingContext2D;

    /**
     * @desc The settings for the canvas rendering context.
     */
    readonly settings: CanvasRenderingContext2DSettings;

    /**
     * @desc The parent element of the canvas. (If provided in options and
     * the canvas has no parent element, append the canvas to that element.)
     */
    readonly parent: Element | null;

    /**
     * @desc The events emitted on `window` on which the canvas should be resized.
     */
    readonly resizeEvents: string[];

    /**
     * @desc The current bounds of the canvas.
     */
    readonly bounds: Bounds;

    /**
     * @desc The listener listening on events indicated by `resizeEvents`.
     */
    readonly resizeListener: Utils.DebounceWrapper<() => void>;

    /**
     * @desc The origin of the canvas in percent. (Default: (0.5, 0.5))
     */
    readonly origin: Vector;

    /**
     * @desc The x component of the origin point of the canvas.
     */
    readonly originX: number;

    /**
     * @desc The y component of the origin point of the canvas.
     */
    readonly originY: number;

    /**
     * @desc The width of the canvas.
     */
    readonly width: number;

    /**
     * @desc The height of the canvas.
     */
    readonly height: number;

    /**
     * @desc The margin of the canvas.
     */
    readonly margin: number;

    /**
     * @desc The ratio of the canvas.
     */
    readonly ratio: number;

    /**
     * @desc Whether to align the canvas whiling scaling.
     */
    align: boolean;

    /**
     * @desc The sizing function to use.
     */
    sizing: SizingFunction;

    /**
     * @desc Whether to save the state of rendering context
     * before rendering and restore it after rendering.
     */
    restoration: boolean;

    /**
     * @desc A shortcut for `resizeListener.delay`.
     */
    resizeDelay: number;

    /**
     * @desc Resize the canvas.
     * @param width The target width of the canvas.
     * @param height The target height of the canvas.
     * @param ratio If provided, also reset the ratio.
     */
    resize(width: number, height: number, ratio?: number): this;

    /**
     * @desc Fill/Clear the canvas.
     * @param color If null, clear the canvas;
     * otherwise, fill the canvas with `color`.
     */
    fill(color: RenderingStyle | null): void;

    /**
     * @desc Render the renderable object.
     */
    render(renderable: Renderable): void;

    /**
     * @desc Convert a position from the document into one in the inner view.
     */
    toInnerPosition(position: VectorLike): Vector;

    /**
     * @desc Convert a position from the inner view into one in the document.
     */
    toOuterPosition(position: VectorLike): Vector;

    /**
     * @desc Create a layer and provide some defaults for it according to the renderer.
     */
    createLayer(options?: LayerOptions): Layer;

    /**
     * @desc Create a reactive vector which updates on resizing.
     * @transform The callback that receives the renderer instance and returns new vectors.
     */
    createUIVector(transform: UIVectorTransform): Vector;

}
```
