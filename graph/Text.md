# Text

```ts
/**
 * @desc The type of the styles of texts.
 */
type TextStyle = ShapeStyle & CanvasTextDrawingStyles;

/**
 * @desc The type of text options. (The explanation of these
 * properties can be found in the definition of the `Text` class.)
 */
type TextOptions = Partial<{
    visible: boolean;
    content: string;
    fillFirst: boolean;
    preferShadow: boolean;
    position: Vector;
    rotation: number;
    style: Partial<TextStyle>;
}>;

/**
 * @desc The class of texts.
 */
class Text implements Renderable {

    /**
     * @desc The defaults of text options.
     */
    static defaults: TextOptions;

    /**
     * @desc The default style of texts.
     */
    static defaultStyle: TextStyle;

    /**
     * @desc Apply the text style to the context of the given renderer.
     */
    static applyStyle(renderer: RendererLike, textStyle: TextStyle): void;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: TextOptions);

    /**
     * @desc Whether the text is visible.
     */
    visible: boolean;

    /**
     * @desc The content of the text.
     */
    content: string;

    /**
     * @desc Whether to do filling before stroking.
     */
    fillFirst: boolean;

    /**
     * @desc Whether to use the native shadow anyway.
     */
    preferShadow: boolean;

    /**
     * @desc The position of the text.
     */
    position: Vector;

    /**
     * @desc The rotation of the text.
     */
    rotation: number;

    /**
     * @desc The style of the text.
     */
    style: TextStyle;

    /**
     * @desc Render the text.
     */
    render(renderer: RendererLike): void;

}
```
