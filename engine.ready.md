<div>

# engine.ready.callback

This function is designed to allow synchronous code to wait until the engine is ready. 

### Usage as follows:
```js
// (method) engine.ready.callback(): void
engine.ready.callback = () => {
    engine.js().then(() => {
        // synchronous code here
    }
}
```

<br>

# engine.ready.scene || camera

These resolves are designed primarily to allow the renderer to wait until there is both a scene and camera before attempting to render to the canvas.

### Usage as follows:
```js
// (parameter) resolve: (value: any) => void
engine.ready.callback = () => {
    engine.js().then(() => {
        // synchronous code here
    }
}
```