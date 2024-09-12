## `std`

### `std::print(value)`
Takes one `string` and prints it to standard output.

### `std::println(value)`
Takes one `string` and prints it to standard output with a trailing newline.

### `std::input(type)`
Takes a `string` that may be either `number`, `string`, `integer`, or `boolean`, and gets a value from standard input with that type.

### `std::typeof(value)`
Takes one value of any type, and returns its type as a `string`.

### `std::crash(message)`
Takes a `string`, and crashes with the string as the reason. Crashing can be recovered from with `try ... recover` statements.

### `std::length(collection)`
Takes a `string`, `list`, or `map`, and returns its length.

## `std::list`

### `std::list::push(list, value)`
Takes a `list` and a value, and pushes that value to the back of the list. Returns `null`.

### `std::list::pop(list)`
Takes a `list`, removes the value at the back of the list, and returns it. Crashes if the list is empty.

## `std::map`

### `std::map::remove(map, key)`
Takes a `map` and a `string`, removes the value at the key, and returns it. Crashes if the map doesn't contain the key.

### `std::map::keys(map)`
Takes a `map`, and returns a `list` containing its keys.

### `std::map::values(map)`
Takes a `map`, and returns a `list` containing its values.

### `std::map::contains(map, key)`
Takes a `map` and a `string`, and returns whether the map has a key of that string.

## `std::string`

### `std::string::find(haystack, needle, index = 0)`
Takes two `strings`, and optionally an `integer` start index, and returns the index in the first string of the second, or `-1` if it couldn't be found.

### `std::string::substring(string, start, end)`
Takes a `string` and two `integer`s, being a start and end index, and returns a range over the input string. Crashes if the start is greater than the end, or either is outside of the string.

### `std::string::upper(string)`
Takes a `string` and returns it in all uppercase.

### `std::string::lower(string)`
Takes a `string` and returns it in all lowercase.

### `std::string::char(byte)`
Takes an `integer` and returns a one-long `string` with that as its only byte. Crashes if the integer is not in the range [1, 255].

### `std::string::byte(string, index = 0)`
Takes a `string`, and optionally an `integer` index, and returns an `integer` with the character at that index. Crashes if the index is not in range.

## `std::math`

### `std::math::pow(base, exp)`
Takes two `number`s and returns the first raised to the power of the second.

### `std::math::sin(value)`
Takes a `number` and returns its sine.

### `std::math::cos(value)`
Takes a `number` and returns its cosine.

### `std::math::tan(value)`
Takes a `number` and returns its tangent.

### `std::math::asin(value)`
Takes a `number` and returns its inverse sine.

### `std::math::acos(value)`
Takes a `number` and returns its inverse cosine.

### `std::math::atan(value)`
Takes a `number` and returns its inverse tangent.

### `std::math::signum(value)`
Takes a `number`, and returns `1` if it's positive, `-1` if it's negative, `0` if it's zero, and `nan` if it's NaN.

### `std::math::abs(value)`
Takes a `number` and returns its magnitude.

### `std::math::floor(value)`
Takes a `number` and returns the closest integral `number` less than or equal to it.

### `std::math::as_int(value)`
Takes a `number` and returns the nearest `integer`.

### `std::math::rand(seed = null)`
Takes a random `number` from `0.0` to `1.0`, exclusive. A seed can be optionally given as an `integer` to seed the randomness, or `null` can be explicitly passed to reset the seed.

### `std::math::parse(string)`
Takes a `string` and returns it parsed as a `number`. Crashes if the string can't be parsed.

### `std::math::pi`
The ratio of a circle's diameter to its circumference.

### `std::math::e`
Euler's number. Defined as `d/dx e^x = e^x`.