<div>

# engine.update

This function is designed to help the user with running a function for every rendered frame rather than running a function per every physics update running at a set interval via engine.fixedUpdate().

(engine.fixedUpdate() is yet to be implemented)

### Usage as follows:
```js
// (property) update: () => void
engine.update = () => {
    engine.camera.focus(object)
    object.rotation.x += 0.01
    object.rotation.y += 0.01
}
```