cmake_minimum_required(VERSION 3.20)
project(DuoOrb LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(duoorb src/main.cpp)

if(MSVC)
  target_compile_options(duoorb PRIVATE /W4 /permissive-)
else()
  target_compile_options(duoorb PRIVATE -Wall -Wextra -Wpedantic)
endif()
