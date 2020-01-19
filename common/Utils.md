# Utils

```ts
/**
 * @desc This is the namespace for utils.
 */
namespace Utils {

    /**
     * @desc Turn non-array types into array types.
     * @param T Any type.
     */
    type ToArray<T> = T extends any[] ? T : [T];

    /**
     * @desc A shortcut for callback types.
     * @param T The type of `this`.
     * @param A The type of arguments.
     * @param R The type of return value.
     */
    type Callback<T = void, A = any[], R = unknown> = (this: T, ...args: ToArray<A>) => R;

    /**
     * @desc The type of debounce callbacks.
     */
    type DebounceCallback = Callback;

    /**
     * @desc The type of debounce wrappers.
     * @param T The callback type.
     */
    interface DebounceWrapper<T extends DebounceCallback> {

        /**
         * @desc The wrapper receives the same arguments as the callback,
         * but it returns nothing.
         */
        (...args: Parameters<T>): void;

        /**
         * @desc A property on the wrapper that indicates the delay.
         */
        delay: number;

    }

    /**
     * @desc The type of throttle callbacks.
     */
    type ThrottleCallback = Callback<any>;

    /**
     * @desc The type of throttle wrappers.
     * @param T The callback type.
     */
    interface ThrottleWrapper<T extends ThrottleCallback> {

        /**
         * @desc The wrapper receives the same arguments as the callback,
         * but its return value depends.
         * @returns What the callback returns if it is invoked; nothing otherwise.
         */
        (...args: Parameters<T>): ReturnType<T> | void;

        /**
         * @desc A property on the wrapper that indicates the threshold.
         */
        threshold: number;

        /**
         * @desc The timestamp of last invocation.
         */
        lastCallTime:number;

    }

    /**
     * @desc The type of cache wrappers.
     * @param T The callback type.
     */
    type CacheWrapper<T extends Callback<any>> = T & {

        /**
         * @desc A property on the wrapper representing the cache map.
         */
        cache: Map<string, ReturnType<T>>;

    };

    /**
     * @desc The namespace for some constants.
     */
    namespace Const {

        /**
         * @desc An empty object used internally.
         */
        const EMPTY_OBJECT: {};

        /**
         * @desc The value that equals `Math.PI * 2`.
         */
        const DOUBLE_PI: number;

        /**
         * @desc The value that equals `Math.PI / 2`.
         */
        const HALF_PI: number;

        /**
         * @desc A string that stands for transparent color.
         */
        const TRANSPARENT = "rgba(0,0,0,0)";

        /**
         * @desc Whether the browser is in touch mode.
         */
        const IS_TOUCH_MODE: boolean;

    }

    /**
     * @desc Remove the element at the index from the array.
     * @param array The array to operate on.
     * @param index The index of the element to remove.
     */
    function removeIndex(array: unknown[], index: number): void;

    /**
     * @desc Insert the item into the array at the given index.
     */
    function insertIndex<T = unknown>(array: T[], index: number, item: T): void;

    /**
     * @desc Mix `a` and `b` according to `k`.
     * @returns `a + (b - a) * k`.
     */
    function mix(a: number, b: number, k: number): number;

    /**
     * @desc Get a random number between `min` and `max`.
     */
    function random(min: number, max: number): number;

    /**
     * @desc Randomly pick one element from the given array.
     */
    function pick<T = unknown>(options: T[]): T;

    /**
     * @desc Transform an angle from radian to degree.
     * @returns `rad / Math.PI * 180`.
     */
    function rad2deg(rad: number): number;

    /**
     * @desc Transform an angle from degree to radian.
     * @returns `deg / 180 * Math.PI`.
     */
    function deg2rad(deg: number): number;

    /**
     * @desc Get the quadratic sum of `a` and `b`.
     * @returns `a * a + b * b`.
     */
    function quadraticSum(a: number, b: number): number;

    /**
     * @desc Get the distance between point (x1, y1) and point (x2, y2).
     */
    function distance(x1: number, y1: number, x2: number, y2: number): number;

    /**
     * @desc Get a wrapper of the callback which delays the invocation
     * and ignores frequent invocation during the delay.
     * @param T The type of the callback.
     * @param callback The callback to debounce.
     * @param delay The delay in milliseconds.
     * (Default: `Utils.debounce.defaultDelay`)
     * @example
     * ```ts
     * function foo() {
     *     console.log('foo');
     * }
     * const bar = Utils.debounce(foo, 100);
     * bar();
     * bar();
     * bar();
     * // Prints only one 'foo' in the console after 10ms.
     * ```
     */
    function debounce<T extends Callback<void, any[], unknown>>(callback: T, delay?: number): DebounceWrapper<T>;


    /**
     * @desc Here are some properties on `debounce`.
     */
    namespace debounce {

        /**
         * @desc The default delay.
         */
        defaultDelay: number;

    }

    /**
     * @desc Get a wrapper of the callback which ignores
     * frequent invocation in the threshold.
     * @param T The type of the callback.
     * @param callback The callback to throttle.
     * @param threshold The threshold in milliseconds.
     * (Default: `Utils.throttle.defaultThreshold`)
     * @example
     * ```ts
     * function foo() {
     *     console.log('foo');
     *     return true;
     * }
     * const bar = Utils.throttle(foo, 100);
     * bar(); // Returns `true` and prints 'foo' in the console immediately.
     * bar(); // Returns nothing and nothing will happen.
     * bar(); // Returns nothing and nothing will happen.
     * ```
     */
    function throttle<T extends Callback<any, any[], unknown>>(callback: T, threshold?: number): ThrottleWrapper<T>;

    /**
     * @desc Here are the properties on `throttle`.
     */
    namespace throttle {

        /**
         * @desc The default threshold.
         */
        let defaultThreshold: number;

    }

    /**
     * @desc Get a cached version of the callback.
     * @param T The type of the callback.
     * @param fn The callback to cache.
     * @example
     * ```ts
     * function double(x: number) {
     *     console.log(x);
     *     return x * 2;
     * }
     * const db = Utils.cache(double);
     * db(3); // Returns `6` and logs `3`.
     * db(3); // Returns `6` but logs nothing.
     * ```
     */
    function cache<T extends Callback<any, any[], unknown>>(fn: T): CacheWrapper<T>;

};
```
