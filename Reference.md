### Data Structures

The following data structures exist in the namespaces `cista::offset` and `cista::raw`:

  - **`vector<T>`**: serializable version of `std::vector<T>`
  - **`string`**: serializable version of `std::string`
  - **`unique_ptr<T>`**: serializable version of `std::unique_ptr<T>`
  - **`hash_map<Key, Value>`**: serializable version of `std::unordered_map` (using Google's Swiss Table)
  - **`ptr<T>`**: serializable pointer: `cista::raw::ptr<T>` is just a `T*`, `cista::offset::ptr<T>` is a specialized data structure that behaves mostly like a `T*` (overloaded `->`, `*`, etc. operators).

Currently, they do not provide exactly the same interface as their `std::` equivalents.

### Serialization and Deserialization Functions

#### Serialization

The following methods can be used to serialize either to a `std::vector<uint8_t>` (default) or to an arbitrary serialization target.

  - **`std::vector<uint8_t> cista::serialize<T>(T const&)`** serializes an object of type `T`and returns a buffer containing the serialized object.
  - **`void cista::serialize<Target, T>(Target&, T const&)`** serializes an object of type `T` to the specified target. Targets are either `cista::buf<Buf>` (where `Buf` can either be a simple `std::vector<uint8_t>` or a `cista::mmap`) or `cista::file`. Custom target structs should provide `write` functions as described [here](#serialization).

#### Deserialization

The following functions exist in `cista::offset` and `cista::raw`:

  - **`T* deserialize<T, cista::mode Mode, Container>(Container&)`** deserializes an object from a `std::vector<uint8_t>` or similar data structure. This function throws a `std::runtimer_error` if the data is not well-formed.
  - **`T* deserialize<T, cista::mode Mode>(uint8_t* from, uint8_t* to)`** deserializes an object from a pointer range. This function throws a `std::runtimer_error` if the data is not well-formed.
  - **`reinterpret_cast<T>(ptr)`**: If you are using offset mode and the machine endian format is the same as the serialized one, you may as well just call call `reinterpret_cast<T>(ptr)`.