# Timer

```ts
/**
 * @desc The type of timer options. (The explanation of these
 * properties can be found in the definition of the `Timer` class.)
 */
export declare type TimerOptions = Partial<{
    delay: number;
    allowRAF: boolean;
    fixDelay: boolean;
}>;
/**
 * @desc The events of timers.
 */
export interface TimerEvents {
    /**
     * @desc Emits when the timer ticks.
     * @param deltaTime The delta time since last tick.
     */
    tick: number;
}
/**
 * @desc The class of timers.
 */
export declare class Timer extends EventEmitter<TimerEvents> {
    /**
     * @desc The threshold delay of `requestAnimationFrame` usage in milliseconds. That is,
     * a frame whose delay is less than this value will use `requestAnimationFrame` if allowed.
     */
    static RAFThreshold: number;
    /**
     * @desc The defaults of timer options.
     */
    static defaults: TimerOptions;
    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: Readonly<TimerOptions>);
    /**
     * @desc Last delta time between last frame and the one before it.
     */
    readonly lastFrameDelay: number;
    /**
     * @desc The duration of last frame.
     */
    readonly lastFrameDuration: number;
    /**
     * @desc Whether the timer is running now.
     */
    readonly isRunning: boolean;
    /**
     * @desc The frame delay of the timer.
     */
    delay: number;
    /**
     * @desc Whether it is allowed to use `requestAnimationFrame` if needed.
     */
    allowRAF: boolean;
    /**
     * @desc Whether to fix the frame delay if needed.
     */
    fixDelay: boolean;
    /**
     * @desc Start the timer.
     */
    start(): void;
    /**
     * @desc Stop the timer.
     */
    stop(): void;
    /**
     * @desc Set the delay and reset the timeout callback immediately.
     */
    reschedule(delay: number): void;
}
```
