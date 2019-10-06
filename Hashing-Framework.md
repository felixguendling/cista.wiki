### Introduction

Writing hashing functions for keys in hash-based containers is a tedious task. However, often hashing a struct involves hashing all its members and combining those hashes. Hashing iterable containers like `std::vector<T>` or `std::set<T>` involves hashing all entries and hash combining the computed hashes.

Cista contains a framework that automatically hashes any composition of scalars, iterable structs (like `vector`, `set`, etc.), and standard layout, non-polymorphic aggregate types. Char arrays are hashed as string. Additionally, it allows to implement a `hash() const -> size_t` member function or an overloaded `std::hash<T>`. Hashing is done recursively.

This hashing function is the default hash of [`cista::hash_map` and `cista::hash_set`](https://github.com/felixguendling/cista/wiki/hash_map-and-hash_set).


### Example

Consider the following struct:

```cpp
struct message {
  int code_{};
  std::string text_;
  std::string type_;
};
```

Depending on the application, a hashing function would probably often just hash all members. This is what `cista::hashing<T>` does. And it does it recursively - e.g if the `message` struct is contained in a `std::vector<message>`:

```cpp
// Hash a single struct.
message k{3, std::string{"4321"}, std::string{"1234"}};
CHECK(cista::hashing<message>{}(k) ==
      // hash message::type_ third
      cista::hash(std::string{"1234"},
                  // hash message::text_ second
                  cista::hash(std::string{"4321"},
                              // hash message::code_ first
                              cista::hash_combine(cista::BASE_HASH, 3))));


// Hash an iterable containers of structs.
std::vector<message> v{{1, std::string{"4321"}, std::string{"1234"}},
                       {2, std::string{"5678"}, std::string{"8765"}}};
CHECK(cista::hashing<std::vector<message>>{}(v) ==
      cista::hash(
          std::string{"8765"},
          cista::hash(std::string{"5678"},
                      cista::hash_combine(
                          cista::hash(std::string{"1234"},
                                      cista::hash(std::string{"4321"},
                                                  cista::hash_combine(
                                                      cista::BASE_HASH, 1))),
                          2))));
```