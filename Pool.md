# Pool

```ts
/**
 * @desc The pools are used manage objects that can be reused.
 * @param T The type of the object to manage.
 * @param O The type of the options of the factory.
 */
class Pool<T, O = any> {
    /**
     * @desc The constructor that receives the object factory and the optional options for it.
     */
    constructor(factory: new (options?: O) => T, options?: O | undefined);
    /**
     * @desc The object factory used to create new objects.
     */
    readonly factory: new (options?: O) => T;
    /**
     * @desc The optional options for the factory.
     */
    options?: O | undefined;
    /**
     * @desc The size of the pool.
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
