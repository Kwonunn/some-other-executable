cmake_minimum_required(VERSION 3.14)
project(SomeExecutable)

include(FetchContent)

FetchContent_Declare(
    some-library
    GIT_REPOSITORY https://git.astron.nl/vivhuzen/some-library.git
    GIT_TAG v1.0.0
)

FetchContent_MakeAvailable(some-library)

add_executable(some-executable src/main.cpp)
target_link_libraries(some-executable PRIVATE some-library)
