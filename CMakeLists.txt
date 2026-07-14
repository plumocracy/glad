cmake_minimum_required(VERSION 3.15)

project(glad VERSION 0.1.36 LANGUAGES C)

add_library(glad STATIC
    src/glad.c
)
add_library(glad::glad ALIAS glad)

target_include_directories(glad
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
)

target_link_libraries(glad
    PRIVATE
        ${CMAKE_DL_LIBS}
)

set_target_properties(glad PROPERTIES
    C_STANDARD 99
    C_STANDARD_REQUIRED YES
    C_EXTENSIONS NO
    POSITION_INDEPENDENT_CODE YES
)
