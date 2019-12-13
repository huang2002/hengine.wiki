# Transition

```ts
/**
 * @desc The type of transition options. (The explanation of these
 * properties can be found in the definition of the `Body` class.)
 */
type TransitionOptions<T extends object = any> = Partial<{
    active: boolean;
    from: number;
    to: number;
    duration: number;
    delay: number;
    loop: boolean;
    timing: TimingFunction;
    target: T | null;
    key: keyof T;
}>;

/**
 * @desc The events of transitions.
 */
interface TransitionEvents {

    /**
     * @desc Emits after the transition starts.
     */
    start: [];

    /**
     * @desc Emits after the transition updates.
     * @param timeScale The time scale.
     */
    update: number;

    /**
     * @desc Emits after the transition ends.
     */
    end: [];

}

/**
 * @desc The class of transitions.
 */
class Transition<T extends object = any> extends EventEmitter<TransitionEvents> implements SceneEffect {

    /**
     * @desc A transition object pool.
     */
    static pool: Pool<Transition<any>, any>;

    /**
     * @desc The defaults of transition options.
     */
    static defaults: TransitionOptions<any>;

    /**
     * @desc The constructor that accepts optional options.
     */
    constructor(options?: TransitionOptions<T>);

    /**
     * @desc Whether the transition is now active.
     */
    active: boolean;

    /**
     * @desc The beginning value of the transition.
     */
    from: number;

    /**
     * @desc The target value of the transition.
     */
    to: number;

    /**
     * @desc The transition of the transition.
     */
    duration: number;

    /**
     * @desc The delay of the transition.
     */
    delay: number;

    /**
     * @desc Whether to repeat the transition after it ends.
     */
    loop: boolean;

    /**
     * @desc The timing function to use.
     */
    timing: TimingFunction;

    /**
     * @desc The optional transition target. If provided, the specific property
     * indicated by the `key` property will be synchronized to the value.
     */
    target: T | null;

    /**
     * @desc The key of the property of `target` to update.
     */
    key: keyof T;

    /**
     * @desc Start the transition.
     */
    start(): void;

    /**
     * @desc Update the transition.
     */
    update(): void;

    /**
     * @desc Pause the transition.
     */
    pause(): void;

    /**
     * @desc Resume the transition.
     */
    resume(): void;

    /**
     * @desc Finish the transition.
     */
    finish(): void;

}
```
