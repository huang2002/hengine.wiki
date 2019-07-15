# Pointer

```ts
/**
 * @desc The type of pointer transform functions.
 */
type PointerTransform = (position: Vector) => Vector;

/**
 * @desc The type of pointer options. (The explanation of these
 * properties can be found in the definition of the `Pointer` class.)
 */
type PointerOptions = Partial<{
    target: EventTarget;
    pretransform: null | PointerTransform;
    transform: null | PointerTransform;
    isTouchMode: boolean;
    holdOnly: boolean;
    clickThreshold: number;
    radius: number;
}>;

/**
 * @desc The type of the parameters of pointer event listeners.
 * @param position The current position of the pointer.
 * @param id The id of the pointer.
 * @param event The native event that triggers this pointer event.
 */
type PointerEventParameters = [Vector, number, Event];

/**
 * @desc The events of pointers.
 */
interface PointerEvents {

    /**
     * @desc Emits after the mouse clicks down or the touch starts.
     */
    start: PointerEventParameters;

    /**
     * @desc Emits after the pointer moves.
     */
    move: PointerEventParameters;

    /**
     * @desc Emits after the mouse ups or the touch ends.
     */
    end: PointerEventParameters;

    /**
     * @desc Emits after the pointer clicks.
     */
    click: PointerEventParameters;

}

/**
 * @desc The class of pointers.
 */
class Pointer extends EventEmitter<PointerEvents> implements BodyLike {

    /**
     * @desc The defaults of pointer options.
     */
    static defaults: PointerOptions;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: PointerOptions);

    /**
     * @desc The event source of the pointer events. (Default: `window`)
     */
    readonly target: EventTarget;

    /**
     * @desc Whether the pointer is in touch mode.
     */
    readonly isTouchMode: boolean;

    /**
     * @desc The current position of the pointer.
     */
    readonly position: Vector;

    /**
     * @desc The current bounds of the pointer.
     */
    readonly bounds: Bounds;

    /**
     * @desc Whether the pointer is now active. (That is, not destroyed.)
     */
    readonly active: boolean;

    /**
     * @desc Whether the pointer is holding now.
     */
    readonly isHolding: boolean;

    /**
     * @desc The map of the time stamps of `start` events. (id->timeStamp)
     */
    readonly startTimeStamps: Map<number, number>;

    /**
     * @desc The map of pointer positions. (id->position)
     */
    readonly positions: Map<number, Vector>;

    /**
     * @desc Whether to emit `move` events while holding only. (Default: `false`)
     */
    holdOnly: boolean;

    /**
     * @desc The time threshold of click events in milliseconds. That is, only a `start` event
     * followed by an `end` event within this time will trigger a `click` event.
     */
    clickThreshold: number;

    /**
     * @desc The pre-transform function to use. (No pre-transform if omitted.)
     */
    pretransform: null | PointerTransform;

    /**
     * @desc The transform function to use. (No transform if omitted.)
     */
    transform: null | PointerTransform;

    /**
     * @desc The radius of the point of the pointer.
     */
    radius: number;

    /**
     * @desc Destroy the pointer. That is, remove the listeners and deactivate it.
     */
    destroy(): void;

}
```
