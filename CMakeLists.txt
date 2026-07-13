cmake_minimum_required(VERSION 3.10)
project(AndlandOS)

# This tells the compiler to look for all .cpp files in your project
file(GLOB_RECURSE SOURCES "*.cpp")

# This creates the firmware file
add_executable(andland_os ${SOURCES})

# Basic settings
set(CMAKE_CXX_STANDARD 17)
