<div>

# engine.add

This function is designed to help the user with loading objects, lights and other 3D objects into the active scene.

### Usage as follows:
```js
// engine.load(THREE.Mesh: object, string: name | optional)
engine.add(playerObject, 'Player')
engine.add(ambientLight)
engine.add(pointLight, 'myPointLight')
```