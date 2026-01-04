cmake_minimum_required(VERSION 4.0)
project(CodeReview VERSION 0.0.1)

set(CMAKE_CXX_STANDARD 20)

find_package(OpenGL REQUIRED)

add_executable(CodeReview2026
        src/reality/core/main.cpp
        src/reality/core/config.h
        src/reality/core/glad.c)

target_include_directories(CodeReview2026 PRIVATE dep)
target_link_libraries(CodeReview2026 glfw OpenGL::GL)