# Sizing

```ts
/**
 * @desc The type of sizing results.
 */
type SizingResult = Readonly<{

    /**
     * @desc The width of the canvas.
     */
    width: number;

    /**
     * @desc The height of the canvas.
     */
    height: number;

    /**
     * @desc The style width of the canvas element.
     */
    styleWidth: number;

    /**
     * @desc The style height of the canvas element.
     */
    styleHeight: number;

    /**
     * @desc The left margin of the canvas element.
     */
    left: number;

    /**
     * @desc The top margin of the canvas element.
     */
    top: number;

    /**
     * @desc The scale of the canvas element.
     */
    scale: number;

}>;

/**
 * @desc The type of sizing functions.
 * @param innerWidth The ideal width of the canvas element.
 * @param innerHeight The ideal height of the canvas element.
 * @param outerWidth The width of the container.
 * @param outerHeight The height of the container.
 * @param margin The margin of the canvas element.
 * @returns The sizing result.
 */
type SizingFunction = (
    innerWidth: number, innerHeight: number,
    outerWidth: number, outerHeight: number,
    margin: number
) => SizingResult;

/**
 * @desc This namespace contains some built-in sizing functions.
 */
namespace Sizing {

    /**
     * @desc Let the canvas take all the available space of the container.
     */
    const Full: SizingFunction;

    /**
     * @desc Just align the canvas in the center of the container.
     */
    const Center: SizingFunction;

    /**
     * @desc Scale the canvas to fit the container.
     */
    const Fit: SizingFunction;

    /**
     * @desc Scale the canvas and adjust its height to take
     * all the available space of the container.
     */
    const FixedWidth: SizingFunction;

    /**
     * @desc Scale the canvas and adjust its width to take
     * all the available space of the container.
     */
    const FixedHeight: SizingFunction;

    /**
     * @desc Scale the canvas to fit the container and then adjust
     * its width or height to take all the available space of the container.
     */
    const Fixed: SizingFunction;

}
```
