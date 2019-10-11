There are now two ways to use Cista:

### Single Header

The `cista.h` single-header file will be generated with the `make cista-test-single-header` target.


### CMake Sub Directory

For larger projects, it is recommended to use Cista as a CMake library:

```CMake
add_subdirectory(cista)
# ...
target_link_libraries(my_target cista)
```

And in your project source code:
```cpp
#include "cista/containers/vector.h"
#include "cista/reflection/to_tuple.h"
// ...
```

You can copy the .zip file from the master branch to your project or add cista as a Git submodule (`git submodule add ...`).

This way, you can include only the headers you need which could improve compilation times.