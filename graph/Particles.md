# Particles

```ts
/**
 * @desc The type of particle initializers.
 * (Its return value will be received by its corresponding `cleaner`.)
 */
type ParticleInitializer<T extends SceneObject = SceneObject, U = unknown> = (particle: T, life: number) => U;

/**
 * @desc The type of particle cleaners.
 * (`legacy` is the return value of its corresponding `initializer`.)
 */
type ParticleCleaner<T extends SceneObject = SceneObject, U = unknown> = (particle: T, legacy: U) => void;

/**
 * @desc The type of particles options. (The explanation of these
 * properties can be found in the definition of the `Particles` class.)
 */
type ParticlesOptions<T extends SceneObject = SceneObject, U = unknown> = Partial<{
    visible: boolean;
    active: boolean;
    offset: Vector;
    pool: Pool<T> | null;
    minLife: number;
    maxLife: number;
    life: number;
    items: T[];
    minCount: number;
    maxCount: number;
    count: number;
    threshold: number;
    initializer: ParticleInitializer<T, U> | null;
    cleaner: ParticleCleaner<T, U> | null;
    sequential: boolean;
    loop: boolean;
}>;

/**
 * @desc The class of particles.
 */
class Particles<T extends SceneObject = SceneObject, U = unknown>
    implements Required<ParticlesOptions<T, U>>, Renderable {

    /**
     * @desc The defaults of particles options.
     */
    static defaults: ParticlesOptions;

    /**
     * @desc The constructor that accepts the optional options.
     */
    constructor(options?: Readonly<ParticlesOptions<T, U>>);

    /**
     * @desc Whether the particles are visible.
     */
    visible: boolean;

    /**
     * @desc Whether the particles are active.
     */
    active: boolean;

    /**
     * @desc The offset of the particles.
     */
    offset: Vector;

    /**
     * @desc The pool used to create the particles.
     * (This is required for creating new particles.)
     */
    pool: Pool<T> | null;

    /**
     * @desc The minimum life of the particles.
     */
    minLife: number;

    /**
     * @desc The maximum life of the particles.
     */
    maxLife: number;

    /**
     * @desc The particle items.
     */
    items: T[];

    /**
     * @desc The minimum count of the particles.
     */
    minCount: number;

    /**
     * @desc The maximum count of the particles.
     */
    maxCount: number;

    /**
     * @desc The initializer of the particles.
     */
    initializer: ParticleInitializer<T, U> | null;

    /**
     * @desc The cleaner of the particles.
     */
    cleaner: ParticleCleaner<T, U> | null;

    /**
     * @desc Whether the particles should be spawned sequentially.
     */
    sequential: boolean;

    /**
     * @desc Whether to always spawn new particles. (If the item count
     * reach the maximum limit, the oldest ones will be replaced with
     * new ones; otherwise, there is nothing special.)
     */
    loop: boolean;

    /**
     * @desc Set both `minLife` and `maxLife` to the given value.
     */
    set life(value: number);

    /**
     * @desc Set both `minCount` and `maxCount` to the given value.
     */
    set count(value: number);

    /**
     * @desc Spawn a new particle. (This will be automatically invoked
     * internally, but you may also invoke it manually if needed.)
     */
    spawn: Utils.ThrottleWrapper<() => void>;

    /**
     * @desc A shortcut for `spawn.threshold`;
     */
    threshold: number;

    /**
     * @desc Clear all the particles.
     */
    clear(): void;

    /**
     * @desc Update the particles.
     */
    update(timeScale: number): void;

    /**
     * @desc Render the particles.
     */
    render(renderer: RendererLike): void;

}

```
