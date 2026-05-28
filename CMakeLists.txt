cmake_minimum_required(VERSION 3.14)
project(SomeExecutable)

include(FetchContent)
include("${CMAKE_SOURCE_DIR}/cmake/fetch-h5cpp.cmake")

add_executable(some-executable src/main.cpp)
