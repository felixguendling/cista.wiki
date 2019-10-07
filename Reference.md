The following data structures exist in the namespaces `cista::offset` and `cista::raw`:

  - **`vector<T>`**: serializable version of `std::vector<T>`
  - **`string`**: serializable version of `std::string`
  - **`unique_ptr<T>`**: serializable version of `std::unique_ptr<T>`
  - **`ptr<T>`**: serializable pointer: `cista::raw::ptr<T>` is just a `T*`, `cista::offset::ptr<T>` is a specialized data structure that behaves mostly like a `T*` (overloaded `->`, `*`, etc. operators).

Currently, they do not provide exactly the same interface as their `std::` equivalents.

### Serialization and Deserialization Functions

#### Serialization

The following methods can be used to serialize either to a `std::vector<uint8_t>` (default) or to an arbitrary serialization target.

  - **`std::vector<uint8_t> cista::serialize<T>(T const&)`** serializes an object of type `T`and returns a buffer containing the serialized object.
  - **`void cista::serialize<Target, T>(Target&, T const&)`** serializes an object of type `T` to the specified target. Targets are either `cista::buf` or `cista::file`. Custom target structs should provide `write` functions as described [here](#serialization).

#### Deserialization

The following functions exist in `cista::offset` and `cista::raw`:

  - **`T* deserialize<T, Container>(Container&)`** deserializes an object from a `std::vector<uint8_t>` or similar data structure. This function throws a `std::runtimer_error` if the data is not well-formed.
  - **`T* deserialize<T>(uint8_t* from, uint8_t* to)`** deserializes an object from a pointer range. This function throws a `std::runtimer_error` if the data is not well-formed.
  - **`T* unchecked_deserialize<T, Container>(Container&)`** deserializes an object from a `std::vector<uint8_t>` or similar data structure. No checking is performed!
  - **`T* unchecked_deserialize<T>(uint8_t* from, uint8_t* to)`** deserializes an object from a pointer range. No checking is performed!

`cista::offset::unchecked_deserialize` performs just a pointer cast!