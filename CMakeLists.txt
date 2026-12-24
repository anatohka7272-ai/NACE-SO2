cmake_minimum_required(VERSION 3.18)
project(nace LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O2 -fvisibility=hidden -Wno-write-strings")

add_library(nace SHARED nace.cpp)
target_link_libraries(nace PRIVATE log dl android)
