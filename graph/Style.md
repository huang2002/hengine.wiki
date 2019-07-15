# Style

```ts
/**
 * @desc The type of renderering styles. A renderering style can be a string
 * describing the color(e.g.,`"#666"`), a canvas gradient, or a canvas pattern.
 */
type RenderingStyle = string | CanvasGradient | CanvasPattern;

/**
 * @desc The type of common styles.
 */
interface CommonStyle {

    /**
     * @desc The blur radius of shadow.
     */
    shadowBlur: number;

    /**
     * @desc The color of shadow.
     */
    shadowColor: string;

    /**
     * @desc The x offset of shadow.
     */
    shadowOffsetX: number;

    /**
     * @desc The y offset of shadow.
     */
    shadowOffsetY: number;

    /**
     * @desc The opacity of the object.
     */
    opacity: number;

};

/**
 * @desc The type of stroke styles.
 */
interface StrokeStyle {

    /**
     * @desc The stroke style. (If null, it strokes nothing.)
     */
    strokeStyle: RenderingStyle | null;

    /**
     * @desc The line width.
     */
    lineWidth: number;

    /**
     * @desc The line cap.
     */
    lineCap: CanvasLineCap;

    /**
     * @desc The line join.
     */
    lineJoin: CanvasLineJoin;

    /**
     * @desc The miter limit.
     */
    miterLimit: number;

    /**
     * @desc The line dash.
     */
    lineDash: number[] | null;

    /**
     * @desc The line dash offset.
     */
    lineDashOffset: number;

}

/**
 * @desc The type of fill styles.
 */
interface FillStyle {

    /**
     * @desc The fill style. (If null, it strokes nothing.)
     */
    fillStyle: RenderingStyle | null;

}

/**
 * @desc The type of the sub namespaces in `Style`.
 * @param T The type of the style that this namespace deals with.
 */
interface SubStyleObject<T> {

    /**
     * @desc The defaults of that style.
     */
    defaults: T;

    /**
     * @desc Apply the style to the context of the given renderer.
     */
    apply(renderer: RendererLike, style: T): void;

}

/**
 * @desc This namespace contains some sub namespaces to deal with styles.
 */
namespace Style {

    /**
     * @desc The sub namespace for common styles.
     */
    const Common: SubStyleObject<CommonStyle>;

    /**
     * @desc The sub namespace for stroke styles.
     */
    const Stroke: SubStyleObject<StrokeStyle>;

    /**
     * @desc The sub namespace for fill styles.
     */
    const Fill: SubStyleObject<FillStyle>;

}

```
