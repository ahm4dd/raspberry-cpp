cmake_minimum_required(VERSION 4.2)
project(raspberry_cpp)

set(CMAKE_CXX_STANDARD 14)

include_directories(.)

add_executable(raspberry_cpp
        main.cpp)
