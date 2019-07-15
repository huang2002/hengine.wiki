# Shape

```ts
/**
 * @desc The type of the styles of shapes.
 */
type ShapeStyle = CommonStyle & StrokeStyle & FillStyle;

/**
 * @desc The type of shape options. (The explanation of these
 * properties can be found in the definition of the `Shape` class.)
 */
type ShapeOptions = BodyOptions & Partial<{
    style: Partial<ShapeStyle>;
    visible: boolean;
    fillFirst: boolean;
    closePath: boolean;
    preferShadow: boolean;
    texture: Renderable | null;
    attachments: Renderable[];
}>;

/**
 * @desc The class of shapes.
 */
abstract class Shape extends Body implements Renderable {

    /**
     * @desc The defaults of shape options.
     */
    static defaults: ShapeOptions;

    /**
     * @desc The default style of shapes.
     */
    static defaultStyle: ShapeStyle;

    /**
     * @desc Apply the shape style to the context of the given renderer.
     */
    static applyStyle(renderer: RendererLike, style: ShapeStyle): void;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: Readonly<ShapeOptions>);

    /**
     * @desc The style of the shape.
     */
    style: ShapeStyle;

    /**
     * @desc Whether the shape is visible.
     */
    visible: boolean;

    /**
     * @desc Whether to do filling before stroking.
     */
    fillFirst: boolean;

    /**
     * @desc Whether to invoke `context.closePath()` after `this.path()`.
     */
    closePath: boolean;

    /**
     * @desc Whether to use the native shadow anyway.
     */
    preferShadow: boolean;

    /**
     * @desc The texture of the shape. (If provided, it will be used
     * as the image of the shape.)
     */
    texture: Renderable | null;

    /**
     * @desc The attachments on the shape. (Will be rendered on the shape.)
     */
    attachments: Renderable[];

    /**
     * @desc An abstract method used to illustrate the path of the shape.
     */
    abstract path(context: CanvasRenderingContext2D): void;

    /**
     * @desc An abstract method used to update the bounds of the shape.
     */
    abstract updateBounds(): void;

    /**
     * @desc Render the shape. (Use `this.path()` internally.)
     */
    render(renderer: RendererLike): void;

}
```
