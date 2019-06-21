# Constraint

```ts
/**
 * @desc The type of styles of constraints.
 */
type ConstraintStyle = CommonStyle & StrokeStyle;
/**
 * @desc The type of constraint options. (The explanation of these properties
 * can be found in the definition of the `Constraint` class.)
 */
type ConstraintOptions = Partial<{
    origin: Vector | Body | null;
    originOffset: Vector;
    target: Body | null;
    targetOffset: Vector;
    force: boolean;
    defer: boolean;
    minLength: number;
    maxLength: number;
    length: number;
    elasticity: number;
    stiffness: number;
    style: Partial<ConstraintStyle>;
}>;
/**
 * @desc The class of constraints.
 */
class Constraint implements Required<ConstraintOptions>, Renderable {
    /**
     * @desc The defaults of constraint options.
     */
    static defaults: ConstraintOptions;
    /**
     * @desc The default style of constraints.
     */
    static defaultStyle: ConstraintStyle;
    /**
     * @desc The constructor which accepts an optional option object.
     * (The options will be merged with the defaults.)
     */
    constructor(options?: ConstraintOptions);
    /**
     * @desc Whether the constraint should be updated after others' updating.
     */
    defer: boolean;
    /**
     * @desc The origin of the constraint.
     */
    origin: Vector | Body | null;
    /**
     * @desc The origin offset of the constraint.
     */
    originOffset: Vector;
    /**
     * @desc The target of the constraint.
     */
    target: Body | null;
    /**
     * @desc The target offset of the constraint.
     */
    targetOffset: Vector;
    /**
     * @desc The minimum length of the constraint.
     */
    minLength: number;
    /**
     * @desc The maximum length of the constraint.
     */
    maxLength: number;
    /**
     * @desc The elasticity of the constraint.
     */
    elasticity: number;
    /**
     * @desc The stiffness of the constraint.
     */
    stiffness: number;
    /**
     * @desc Whether to force the `target` to move even if it is not active.
     */
    force: boolean;
    /**
     * @desc The style of the constraint.
     */
    style: ConstraintStyle;
    /**
     * @desc Set both `minLength` and `maxLength` to `value`.
     */
    set length(value: number);
    /**
     * @desc Update the state of the constraint.
     * @param timeScale The time scale. (Typically calculated by a timer.)
     */
    update(timeScale: number): void;
    /**
     * @desc Render the constraint.
     */
    render(renderer: RendererLike): void;
}
```
