# Sprite

```ts
/**
 * @desc The type of image-like objects.
 */
type ImageLike = HTMLImageElement | HTMLVideoElement | HTMLCanvasElement | ImageBitmap | OffscreenCanvas;

/**
 * @desc The type of sprite options. (The explanation of these
 * properties can be found in the definition of the `Sprite` class.)
 */
type SpriteOptions = Partial<{
    visible: boolean;
    position: Vector;
    image: ImageLike;
    style: Partial<CommonStyle>;
    clipX: number;
    clipY: number;
    clipWidth: number;
    clipHeight: number;
    width: number;
    height: number;
    rotation: number;
}>;

/**
 * @desc The class of sprites.
 */
class Sprite implements Renderable {

    /**
     * @desc The defaults of sprite options.
     */
    static defaults: SpriteOptions;

    /**
     * @desc The default style of sprites.
     */
    static defaultStyle: CommonStyle;

    /**
     * @desc Create a sprite from the given source.
     * @param src The source url of the sprite.
     * @param options The optional sprite options.
     */
    static of(src: string, options?: Readonly<SpriteOptions>): Sprite;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: Readonly<SpriteOptions>);

    /**
     * @desc Whether the sprite is visible.
     */
    visible: boolean;

    /**
     * @desc The position of the sprite.
     */
    position: Vector;

    /**
     * @desc The image of the sprite.
     */
    image: ImageLike;

    /**
     * @desc The style of the sprite.
     */
    style: CommonStyle;

    /**
     * @desc The x position of the clip of the sprite.
     */
    clipX: number;

    /**
     * @desc The y position of the clip of the sprite.
     */
    clipY: number;

    /**
     * @desc The width of the clip of the sprite.
     */
    clipWidth: number;

    /**
     * @desc The height of the clip of the sprite.
     */
    clipHeight: number;

    /**
     * @desc The width of the sprite.
     */
    width: number;

    /**
     * @desc The height of the sprite.
     */
    height: number;

    /**
     * @desc The rotation of the sprite.
     */
    rotation: number;

    /**
     * @desc Load the sprite from the given source.
     * @param src The source of the sprite to load.
     * @param onSuccess The success callback.
     * @param onFailure The failure callback.
     */
    load(
        src: string,
        onSuccess?: Utils.Callback<GlobalEventHandlers, Event, void>,
        onFailure?: Utils.Callback<GlobalEventHandlers, [Event | string], void>
    ): this;

    /**
     * @desc Render the sprite.
     */
    render(renderer: RendererLike): void;

}
```
