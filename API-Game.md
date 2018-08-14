# HEngine.Game

```ts
new HEngine.Game(options?);
```

This is the `Game` constructor.

## Options

You can pass most game properties in `gameOptions`, and there are some special options:

### timer

This option will be passed to `Timer` constructor. See [Timer](API-Timer#options) for more information about `TimerOptions`.

### renderer

This option will be passed to `Renderer` constructor. See [Renderer](API-Renderer#options) for more information about `RendererOptions`.

### pointer

This option will be passed to `Pointer` constructor. See [Pointer](API-Pointer#options) for more information about `PointerOptions`.

## Properties

### timer

This is a `Timer` instance used by the game. See [Timer](API-Timer) for more information about it.

### baseTime

This is a number which is used to calculate the `timeScale` passed to `update` of items: `timeScale = deltaTime / baseTime`.

### maxTimeGap

This is a number. When the delta time is larger than this number, the that update will be passed.

### defaultGap

This will be the value of `timer.gap` if `curScene.gap` is not defined. By default, this is set to `timer.gap` while constructing.

### defaultFps

This is linked to `defaultGap`. (`defaultFps = 1000 / defaultGap`)

### pointer

This is a `Pointer` instance used by the game. See [Pointer](API-Pointer) for more information about it.

### renderer

This is a `Renderer` instance used by the game. See [Renderer](API-Renderer) for more information about it.

### redrawOnResize

This is a boolean that tells whether to redraw while resizing.

### curScene

This is a reference to the scene that is currently shown.

### enterImmediately

This is a boolean telling whether scene should be entered synchronously or not.

### scenes

This is a map storing named scenes.

### waitScene

This is a string that stands for the name of the scene that is being waited.

### waitSceneArgs

This is an array representing the args for the waited scene.

### debug

This is a boolean which tells whether it is in debug mode. Please set debug option in the options passed to `Game` constructor because something need to be done for debug mode in the constructor.

### debugTexts

This is a [`TextGroup`](API-TextGroup) instance representing the debug information.

### debugInfoUpdaters

This is an array of debug info updaters. A debug info updater receives a [`Text`](API-Text) and updates it with some debug info. (There are some initial ones in this array: `HEngine.FpsGetter`, `HEngine.ItemsGetter`, `HEngine.CollisionsGetter`.)

### debugTextOptions

This is the [`TextOptions`](API-Text#options) for debug texts.

### autoJustifyDebugTexts

This is a boolean which tells whether to justify the position of debug texts while resizing.

## Methods

(TBC)
