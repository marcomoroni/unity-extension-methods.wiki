# Some extension methods for Unity

### `Vector2`

* `With()`

   ``` cs
   /// Change x and/or y
   Vector2 b = a.With(x: 5.2f);
   Vector2 c = a.With(y: 2.1f);
   Vector2 d = a.With(x: 4.8f, y: 9.1f);
   ```

### `Vector2Int`

* `With()`

### `Vector3`

* `With()`
* `DirectionTo()`

### `Vector3Int`

* `With()`

### `Vector4`

* `With()`

### `Transform`

* `DirectionTo()`

### `IList`

* `Shuffle()`
* `GetRandom()`
* `GetAndRemoveRandom()`
* `GetLast()`
* `GetAndRemoveLast()`
* `GetFirst()`
* `GetAndRemoveFirst()`

### `Rigidbody`

* `ChangeDirection()`

   ``` cs
   rigidbody.ChangeDirection(Vector3.left);
   ```