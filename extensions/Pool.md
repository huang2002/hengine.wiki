# Pool

```ts
/**
 * @desc The type of pool callbacks.
 */
type PoolCallback<T> = (item: T) => void;

/**
 * @desc The type of pool options. (The explanation of these
 * properties can be found in the definition of the `Pool` class.)
 */
interface PoolOptions<T, O = any> {
    options?: O;
    initializer?: PoolCallback<T> | null;
    cleaner?: PoolCallback<T> | null;
}

/**
 * @desc The pools are used to manage objects that can be reused.
 * @param T The type of the object to manage.
 * @param O The type of the options of the factory.
 */
class Pool<T, O = any> {

    /**
     * @desc The constructor that receives the object factory and some optional options.
     */
    constructor(factory: new (options?: O) => T, options?: PoolOptions<T, O>);

    /**
     * @desc The object factory used to create new objects.
     */
    readonly factory: new (options?: O) => T;

    /**
     * @desc The optional options for the factory.
     */
    options?: O;

    /**
     * @desc The initializer of items.
     */
    initializer: PoolCallback<T> | null;

    /**
     * @desc The cleaner of items.
     */
    cleaner: PoolCallback<T> | null;

    /**
     * @desc The size of the pool. (Can be set to a given number
     * to prepare some objects in the pool.)
     */
    size: number;

    /**
     * @desc Get an object from the pool. (New objects will be created if needed.)
     */
    get(): T;

    /**
     * @desc Add an object to the pool so that it can be reused later.
     */
    add(object: T): this;

}
```
