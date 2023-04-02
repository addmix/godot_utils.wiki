# Globals

<details><summary> 

## AlgorithmUtils</summary>
### Functions
* `get_random_ints(amount : int) -> Array` Returns an array of random integers with length `amount`
* `exclude_by_value(input : Array, exclude : Variant) -> Array` Returns the array passed into `input` with values matching `exclude` omitted.
</details>

<details><summary> 

## ArrayUtils</summary>
### Functions
* `intersect(arr1 : Array, arr2 : Array) -> Array` Returns an array containing only values present in both input arrays. If each array has dissimilar number of duplicate entries, unexpected behavior may be present.
* `difference(arr1 : Array, arr2 : Array) -> Array` Returns `arr1` with values from `arr2`removed. If each array has dissimilar number of duplicate entries, unexpected behavior may be present.
</details>

<details><summary> 

## FileUtils</summary>
### Functions
* `get_files_in_directory(path : String) -> PackedStringArray` Returns a PackedStringArray containing the filenames of all files in the supplied directory path.
* `find_files_of_type(path : String, type : String) -> PackedStringArray` Returns a PackedStringArray containing the filenames of all files matching the file type extension supplied in `type`.
* `find_file_of_type(path : String, type : String) -> String` Returns the filename of the first file with the given file type extension supplied in `type`.
* `load_dictionary_from_config_file(path : String) -> Dictionary` Loads a config file, and places key value pairs into a dictionary. See `save_dictionary_as_config_file()`.
* `save_dictionary_as_config_file(path : String, value : Dictionary) -> void` Saves dictionary as a config file. See `load_dictionary_from_config_file()`.
</details>

<details><summary> 

## MathUtils</summary>
### Constants
#### `float` constants.
* `E = 2.718281828459045` Eulers number.

### Functions
#### type-less functions.
* `toggle(condition : bool, _true : Variant, _false : Variant) -> Variant` Branchless toggle function. Returns `_true` or `_false` depending on `condition` without branching. Both `_true` and `_false` must be of the same type, must be capable of summation, and must be capable of multiplying with `float`.

#### `float` functions.
* `bias(x : float, bias : float) -> float` Biases the value `x` according to the bias factor `bias`.
* `float_toggle(condition : bool, _true : float, _false : float) -> float` Branchless toggle function for floats. Returns `_true` or `_false` depending on `condition` without branching. See `toggle()`
* `mix(a : float, b : float, amount : float) -> float` Mix operation.
* `move_to(position : float, target : float, speed : float = 1.0) -> float` Deprecated, use GDScript global `move_toward()` function instead. Moves `position` towards `target` by `speed` amount without overshoot.
* `polynomial_smin(a : float, b : float, k : float = 0.1) -> float` Performs the polynomial smooth minimum operation between `a` and `b` by factor `k`.
* `sigmoid(x : float, e : float = E) -> float` Sigmoid bias function.

#### Matrix operations.
* `check_squareness(a : Array) -> void` Pushes an error if given matrix is not square.
* `identity_matrix(n : int) -> Array` Creates an identity matrix with side length of `n`.
* `inverse(a : Array) -> Array` Returns the inverse of the passed matrix.
* `multiply(a : Array, b : Array) -> Array` Multiplies the two passed matrices. Non-commutative.
* `zero_matrix(nX : int, nY : int) -> Array` Creates a matrix with dimensions `x, y` that is populated with the value 0.
</details>

<details><summary> 

## NodeUtils</summary>
### Functions
* `get_descendants(obj : Node) -> Array` Returns all descendants of specified node. Recursive function.
* `get_first_parent_which_is_a(obj : Node, type) -> Node` Finds the first ancestor node of specified type.
</details>

<details><summary> 

## Physics2DUtils</summary>
### Functions
* `get_point_velocity(node : PhysicsBody2D, relative_position : Vector2) -> Vector2` Returns the point velocity of PhysicsBody2D `node` at the given `relative_position`.
* `proportional_navigation(delta : float, position : Vector2, velocity : Vector2, target_position : Vector2, target_velocity : Vector2, proportionality_constant : float = 4.0) -> float` Calculates proportional navigation. Returned value is the rotation that the velocity vector needs to achieve to collide with the target defined in `target_position`.
</details>

<details><summary> 

## Physics3DUtils</summary>
### Functions
* `get_point_velocity(node : PhysicsBody3D, relative_position : Vector3) -> Vector3` Returns the point velocity of PhysicsBody3D `node` at `relative_position`. `relative_position` is in the global rotation space, but centered on `node`'s position.

#### Proportional Navigation
* `true_proportional_navigation(proportionality_constant : float, closing_velocity : float, los_rate : Vector2) -> Vector2` Returns the rotation command necessary to intersect a targetted object. `los_rate` is the rate of change in angle of a line of sight vector from an observer to it's target. Similar to the way a moving object would pan across a camera's field of view.
* `augmented_proportional_navigation(proportionality_constant : float, closing_velocity : float, los_rate : Vector2, normal_acceleration : float, los_delta : Vector2) -> Vector2` Returns the rotation command necessary to intersect a targetted object. See `true_proportional_navigation()`. More accurate than `true_proportional_navigation()`, accounts for acceleration along the line of sight vector.
</details>

<details><summary> 

## PluginUtils</summary>
### Functions
* `get_plugin_list() -> Array` Returns a list of plugins found in the `addons` folder. Does not discriminate enabled plugins.

## [SettingsUtils](settings_utils.md)
### Functions
* `ifndef(setting : String, default_value) -> Variant` Defines a project setting `setting` to `default_value` if one is not already defined. Returns the value of setting, or default.
</details>

<details><summary> 

## TransformUtils</summary>
### Functions
* `quat_to_axis_angle(quat : Quaternion) -> Quaternion` Quantifies a rotation `quat` in an axis-angle format. Returns a Quaternion where xyz form the Vector3 axis, and w is the angle of rotation.
</details>

<details><summary> 

## UnitsUtils</summary>
Utilities for converting different units.

### Functions
#### Speed conversions
* `meters_per_second_to_feet_per_second(ms : float) -> float` Converts meters per second (`mps`, `m/s`) to feet per second (`fps`, `ft/s`).
* `meters_per_second_to_knots(ms : float) -> float` Converts meters per second to knots (nautical miles per hour).
* `meters_per_second_to_miles_per_hour(ms : float) -> float` Converts meters per second to miles per hour (`mph`).
* `meters_per_second_to_kilometers_per_hour(ms : float) -> float` Converts meters per second to kilometers per hour (`kph`, `km/h`).

#### Distance conversions
* `meters_to_feet(m : float) -> float` Converts meters (`m`) to feet (`ft`).
* `meters_to_kilometers(m : float) -> float` Converts meters to kilometers (`km`).
* `meters_to_miles(m : float) -> float` Converts meters to miles ('mi').

#### Acceleration conversions
* `meters_per_second_squared_to_gs(ms2 : float) -> float` Converts meters per second squared (`m/s^2`) to G force (`G`).
* `meters_per_second_squared_to_feet_per_second_squared(ms2 : float) -> float` Converts meters per second squared to feet per second squared (`ft/s^2`).
</details>

<details><summary> 

## Vector2Utils</summary>
### Functions
* `move_toward_individual(position : Vector2, target : Vector2, delta : float = 1.0) -> Vector2` Moves each axis towards `target` individually.
* `rand_range(a : Vector2, b : Vector2) -> Vector2`
* `closest_point_on_line_clamped(a : Vector2, b : Vector2, c : Vector2) -> Vector2`
* `closest_point_on_line(a : Vector2, b : Vector2, c : Vector2) -> Vector2`

#### Distance functions
* `distance_manhattan(a : Vector2, b : Vector2) -> float` Returns the distance between `a` and `b` using the manhattan (taxicab) distance formula.
* `distance_chebyshev(a : Vector2, b : Vector2) -> float` Returns the distance between `a` and `b` using the chebyshev distance formula.

#### Length functions
* `clamp_length(v : Vector2, length : float) -> Vector2` Limits the length of vector `v` to `length`.
* `length_manhattan(a : Vector2) -> float`
* `length_chebyshev(a : Vector2) -> float`
</details>

<details><summary> 

## Vector3Utils</summary>
### Functions
* `move_toward_individual(position : Vector3, target : Vector3, delta : float = 1.0) -> Vector3` Moves each axis towards `target` individually.
* `rand_range(a : Vector3, b : Vector3) -> Vector3`
* `closest_point_on_line(a : Vector3, b : Vector3, c : Vector3) -> Vector3`
* `closest_point_on_line_clamped(a : Vector3, b : Vector3, c : Vector3) -> Vector3`
* `closest_point_on_line_normalized(a : Vector3, b : Vector3, c : Vector3) -> float`

#### Distance functions
* `distance_manhattan(a : Vector3, b : Vector3) -> float` Returns the distance between `a` and `b` using the manhattan (taxicab) distance formula.
* `distance_chebyshev(a : Vector3, b : Vector3) -> float` Returns the distance between `a` and `b` using the chebyshev distance formula.

#### Length functions
* `clamp_length(v : Vector3, length : float) -> Vector3` Limits the length of vector `v` to `length`.
* `length_manhattan(a : Vector3) -> float`
* `length_chebyshev(a : Vector3) -> float`
</details>