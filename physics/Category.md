# Category

```ts
/**
 * @desc The type of category tags.
 */
type CategoryTag = string | symbol;

/**
 * @desc The type of category records.
 */
type CategoryRecord = [CategoryTag, number];

/**
 * @desc This namespace contains some properties and methods to deal with categories.
 */
namespace Category {

    /**
     * @desc The maximum category count.
     */
    const MAX_COUNT = 32;

    /**
     * @desc The full mask.
     */
    const FULL_MASK = 0xFFFF_FFFF;

    /**
     * @desc The category registry used internally to store categories and their tags.
     */
    let registry: CategoryRecord[];

    /**
     * @desc This property stores the current count of categories.
     */
    let count: number;

    /**
     * @desc Get next category.
     */
    function next(): number;

    /**
     * @desc Get the category for the given tag. (The same tag will have the same category.)
     */
    function for(tag: CategoryTag): number;

    /**
     * @desc Get the tag for the given category if it exists.
     */
    function tagFor(category: number): CategoryTag | void;

}
```
