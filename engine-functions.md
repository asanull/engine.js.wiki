<br>

# engine.load()

This function is designed to help the user with loading scenes and helpers into the active scene.

### Usage as follows:
```js
engine.load(menuScene, 'Menu')    // engine.load(THREE.Scene: scene, string: name | optional)
```

<br>

# engine.add()

This function is designed to help the user with loading objects, lights and cameras into the active scene.

### Usage as follows:
```js
engine.add(playerObject, 'Player')    // engine.load(THREE.Mesh: object, string: name | optional)
```

<br>

# engine.object()

This function is designed to help the user with creating basic objects, this function will be expanded in the future to work with more complex objects.

### Usage as follows:
```js
engine.object(cubeGeometry, cubeMaterial, 'Cube')    // engine.object(THREE.Geometry: geometry, THREE.MeshStandardMaterial || THREE.MeshBasicMaterial: material, string: name | optional)        
```
<br>

# engine.getKey()

This function is designed to help the user with getting the state of pressed keys.<br>
Will return true when the key is being pressed and false when it is not

### Usage as follows:
```js
engine.getKey('w')    // engine.getKey(string: character)
```
