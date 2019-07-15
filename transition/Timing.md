# Timing

```ts
/**
 * @desc A timing function is just a function that accepts an number
 * between 0 and 1 and returns a new number between 0 and 1. (All included.)
 */
type TimingFunction = (x: number) => number;

/**
 * @desc This namespace contains some timing functions and helpers to create timing functions.
 */
namespace Timing {

    /**
     * @desc Equals to `x => x`.
     */
    const linear: TimingFunction;

    /**
     * @desc Create a cubic bezier curve timing function
     * where (x1, y1) and (x2, y2) are the two control points.
     */
    function cubic(x1: number, y1: number, x2: number, y2: number): TimingFunction;

    /**
     * @desc Here are some properties on `cubic`.
     */
    namespace cubic {

        /**
         * @desc The accuracy of cubic bezier curve calculation.
         */
        let accuracy: number;

    }

    /**
     * @desc Equals to `cubic(.25, .2, .25, 1)`.
     */
    const ease: TimingFunction;

    /**
     * @desc Equals to `cubic(.42, 0, 1, 1)`.
     */
    const easeIn: TimingFunction;

    /**
     * @desc Equals to `cubic(0, 0, .58, 1)`.
     */
    const easeOut: TimingFunction;

    /**
     * @desc Equals to `cubic(.42, 0, 0.25, 1)`.
     */
    const easeInOut: TimingFunction;

    /**
     * @desc Create a step timing function.
     * @param stepCount The count of total steps.
     * @param start Whether to jump at the start of each step. (Default: `false`)
     */
    function steps(stepCount: number, start?: boolean): TimingFunction;

}
```
