cmake_minimum_required(VERSION 3.10)
project(mts)


set(CMAKE_CXX_STANDARD 20)

file(GLOB_RECURSE SRC_FILES "src/*.cpp")
add_executable(mts ${SRC_FILES})


target_include_directories(mts PRIVATE include)


