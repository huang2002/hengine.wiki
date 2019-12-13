# Paragraph

```ts
/**
 * @desc The type of paragraph options. (The explanation of these
 * properties can be found in the definition of the `Paragraph` class.)
 */
type ParagraphOptions = Partial<{
    visible: boolean;
    lines: string[];
    lineHeight: number;
    indent: number;
    fillFirst: boolean;
    preferShadow: boolean;
    position: Vector;
    rotation: number;
    style: Partial<TextStyle>;
}>;

/**
 * @desc The class of paragraphs.
 */
class Paragraph implements Renderable {

    /**
     * @desc The defaults of paragraph options.
     */
    static defaults: ParagraphOptions;

    /**
     * @desc The default style of paragraphs.
     */
    static defaultStyle: TextStyle;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: ParagraphOptions);

    /**
     * @desc Whether the paragraph is visible.
     */
    visible: boolean;

    /**
     * @desc An array of strings representing the lines of the paragraph.
     */
    lines: string[];

    /**
     * @desc The line height of the paragraph.
     */
    lineHeight: number;

    /**
     * @desc The indent of the paragraph.
     */
    indent: number;

    /**
     * @desc Whether to do filling before stroking.
     */
    fillFirst: boolean;

    /**
     * @desc Whether to use the native shadow anyway.
     */
    preferShadow: boolean;

    /**
     * @desc The position of the paragraph.
     */
    position: Vector;

    /**
     * @desc The rotation of the paragraph.
     */
    rotation: number;

    /**
     * @desc The style of the paragraph.
     */
    style: TextStyle;

    /**
     * @desc Render the paragraph.
     */
    render(renderer: RendererLike): void;

}
```
