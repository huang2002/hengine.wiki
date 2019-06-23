# Inspector

```ts
/**
 * @desc The type of inspector callbacks each of which accepts the engine instance
 * and returns a string that contains the inspection information. (Some built-in
 * inspector callbacks are contained in `Inspector.defaults.callbacks`. So if you
 * want to add you own ones, you may use `Inspector.defaults.callbacks.push()`
 * to do that.)
 */
export declare type InspectorCallback = Utils.Callback<void, Engine, string>;
/**
 * @desc The type of inspector options. (The explanation of these
 * properties can be found in the definition of the `Inspector` class.)
 */
export declare type InspectorOptions = Partial<{
    paragraph: Paragraph;
    callbacks: InspectorCallback[];
    boundsStroke: RenderingStyle | null;
    boundsStrokeWidth: number;
    velocityStroke: RenderingStyle | null;
    velocityStrokeWidth: number;
    velocityStrokeScale: number;
}>;
/**
 * @desc The class of inspectors.
 */
export declare class Inspector {
    /**
     * @desc The defaults of inspector options.
     */
    static defaults: InspectorOptions;
    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: InspectorOptions);
    /**
     * @desc The paragraph instance used to display the inspection information.
     */
    readonly paragraph: Paragraph;
    /**
     * @desc The inspector callbacks.
     */
    callbacks: InspectorCallback[];
    /**
     * @desc If provided, stroke the bounds of the objects in current scene with that color.
     */
    boundsStroke: RenderingStyle | null;
    /**
     * @desc The width of the bounds strokes.
     */
    boundsStrokeWidth: number;
    /**
     * @desc If provided, use segments to show the velocities of the objects
     * in current scene with that color.
     */
    velocityStroke: RenderingStyle | null;
    /**
     * @desc The width of the velocity strokes.
     */
    velocityStrokeWidth: number;
    /**
     * @desc The scale of the velocity strokes.
     */
    velocityStrokeScale: number;
    /**
     * @desc Update the inspection information according to the given engine instance.
     */
    update(engine: Engine): void;
    /**
     * @desc Render the inspection information.
     */
    render(renderer: Renderer): void;
}
```
