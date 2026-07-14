# GLAD OpenGL Loader

This repository contains a generated [GLAD](https://glad.dav1d.de/) loader for
OpenGL 4.1 using the compatibility profile. It is intended to be included in a
larger CMake project as a Git submodule.

## Add it to a project

Add this repository beneath your project's source tree, for example in
`external/glad`:

```sh
git submodule add <repository-url> external/glad
git submodule update --init --recursive
```

Then add GLAD and link its namespaced target in the parent `CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.15)
project(my_project LANGUAGES C CXX)

add_subdirectory(external/glad)

add_executable(my_app
    src/main.cpp
)

target_link_libraries(my_app
    PRIVATE
        glad::glad
)
```

Linking `glad::glad` automatically makes the `include` directory available to
`my_app`, so the loader can be included with:

```cpp
#include <glad/glad.h>
```

Include `glad/glad.h` before headers that include the platform OpenGL header.

## Initialize GLAD

Create an OpenGL context with a windowing library such as GLFW or SDL, make the
context current, and only then initialize GLAD. GLAD loads OpenGL functions for
the current context; it does not create the context itself.

When using GLFW:

```cpp
#define GLFW_INCLUDE_NONE
#include <glad/glad.h>
#include <GLFW/glfw3.h>

#include <cstdlib>

int main()
{
    if (glfwInit() != GLFW_TRUE) {
        return EXIT_FAILURE;
    }

    GLFWwindow* window = glfwCreateWindow(800, 600, "OpenGL", nullptr, nullptr);
    if (window == nullptr) {
        glfwTerminate();
        return EXIT_FAILURE;
    }

    glfwMakeContextCurrent(window);

    if (gladLoadGLLoader(reinterpret_cast<GLADloadproc>(glfwGetProcAddress)) == 0) {
        glfwDestroyWindow(window);
        glfwTerminate();
        return EXIT_FAILURE;
    }

    while (glfwWindowShouldClose(window) == GLFW_FALSE) {
        glClear(GL_COLOR_BUFFER_BIT);
        glfwSwapBuffers(window);
        glfwPollEvents();
    }

    glfwDestroyWindow(window);
    glfwTerminate();
    return EXIT_SUCCESS;
}
```

The parent project must also provide and link the context/windowing library. For
example, if it already defines a `glfw` target:

```cmake
target_link_libraries(my_app
    PRIVATE
        glad::glad
        glfw
)
```

If a context library does not expose a function-address callback, this generated
loader also provides `gladLoadGL()`, which attempts to load the system OpenGL
library directly. It must still be called after an OpenGL context is current:

```cpp
if (gladLoadGL() == 0) {
    // OpenGL loading failed.
}
```
