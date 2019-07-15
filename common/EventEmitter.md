# EventEmitter

```ts
/**
 * @desc An event emitter emits events to specific listeners attached to it.
 * @param E A map describing the events and their expected arguments.
 * @example
 * ```ts
 * type Events = {
 *     foo: [string, number];
 *     bar: [];
 * };
 * const eventEmitter = new EventEmitter<Events>();
 * ```
 */
class EventEmitter<E extends object = any> {

    /**
     * @desc Attach the listener specific to the event to the event emitter.
     * @param event The event that the listener listens to.
     * @param listener The listener to be attached.
     * @param once Whether to detach the listener after calling it. (Default: `false`)
     */
    on<T extends keyof E>(event: T, listener: (this: this, ...args:E[T]) => void, once?: boolean): this;

    /**
     * @desc Detach the specific listener. (You need to provide the same arguments passed to `on`.)
     */
    off<T extends keyof E>(event: T, listener: (this: this, ...args:E[T]) => void, once?: boolean): this;

    /**
     * @desc This method is similar to `on` but it forces `once` to be `true`.
     */
    once<T extends keyof E>(event: T, listener: (this: this, ...args:E[T]) => void): this;

    /**
     * @desc Emit an event and tell whether there are any listeners listening to the event.
     * @returns `true` if there is at least one listener listening to the event; `false` otherwise.
     */
    emit<T extends keyof E>(event: T, ...args: E[T]): boolean;

    /**
     * @desc Detach all the listeners listening to the event.
     */
    clearEvent<T extends keyof E>(event: T): this;

    /**
     * @desc Detach all the listeners on the event emitter.
     */
    clearEvents(): this;

}
```
