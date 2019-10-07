### Data Structures

The following data structures exist in the namespaces `cista::offset` and `cista::raw`:

  - **`vector<T>`**: serializable version of `std::vector<T>`
  - **`string`**: serializable version of `std::string`
  - **`unique_ptr<T>`**: serializable version of `std::unique_ptr<T>`
  - **`hash_map<K, V>`**: serializable version of `std::unordered_map` (using Google's Swiss Table)
  - **`ptr<T>`**: serializable pointer: `cista::raw::ptr<T>` is just a `T*`, `cista::offset::ptr<T>` is a specialized data structure that behaves mostly like a `T*` (overloaded `->`, `*`, etc. operators).

Currently, they do not provide exactly the same interface as their `std::` equivalents.

### Serialization and Deserialization Functions

#### Mode

Serialization and deserialiazation have to use the same mode. This can be ensured by storing the mode in a `constexpr` variable. This variable can then be passed to `cista::serialize()` and `cista::deserialize()`.

The `cista::mode` enum provides the following values:

  - `NONE` - default mode (default values are listed below)
  - `UNCHECKED` - do no bounds checks for types (only affects deserialization)
  - `WITH_VERSION` - store the [data structure version](https://github.com/felixguendling/cista/wiki/Data-Structure-Versioning) (8 byte), default value: off
  - `WITH_INTEGRITY` - store a hash sum of the serialized data (8 byte), default value: off
  - `SERIALIZE_BIG_ENDIAN` - use big endian format when serializing (default: little endian)
  - `DEEP_CHECK` - apply deep checking for security (only affects deserialization)

The stored data structure version (`cista::mode::WITH_VERSION`) and hash sum (`cista::mode::WITH_INTEGRITY`) are checked at deserialization (if available).

Note that you cannot store the integrity checksum and/or data structure version and omit the flag at deserialization because they affect where the actual data starts.

These values work as a bit mask.

Example:
```cpp
constexpr auto const MODE = cista::mode::WITH_VERSION |
                            cista::mode::WITH_INTEGRITY |
                            cista::mode::DEEP_CHECK;
```

#### Serialization

The following methods can be used to serialize either to a `std::vector<uint8_t>` (default) or to an arbitrary serialization target.

  - **`std::vector<uint8_t> cista::serialize<mode Mode = mode::NONE, T>(T const&)`** serializes an object of type `T` and returns a buffer containing the serialized object.
  - **`void cista::serialize<mode const Mode = mode::NONE, Target, T>(Target&, T const&)`** serializes an object of type `T` to the specified target. Targets are either `cista::buf<Buf>` (where `Buf` can either be a simple `std::vector<uint8_t>` or a `cista::mmap`) or `cista::file`. Custom target structs should provide `write` functions as described [here](#serialization).

#### Deserialization

The following functions exist in `cista::offset` and `cista::raw`:

  - **`T* deserialize<T, cista::mode Mode = cista::mode::NONE, Container>(Container&)`** deserializes an object from a `std::vector<uint8_t>` or similar data structure. This function throws a `std::runtimer_error` if the data is not well-formed.
  - **`T* deserialize<T, cista::mode Mode = cista::mode::NONE>(uint8_t* from, uint8_t* to)`** deserializes an object from a pointer range. This function throws a `std::runtimer_error` if the data is not well-formed.
  - **`reinterpret_cast<T>(ptr)`**: If you are using offset mode and the machine endian format is the same as the serialized one, you may as well just call call `reinterpret_cast<T>(ptr)`.