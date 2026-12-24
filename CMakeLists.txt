cmake_minimum_required(VERSION 3.21)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_VISIBILITY_PRESET hidden)

project(CustomGoIndicator VERSION 1.0.0)

if (NOT WIN32)
    message(FATAL_ERROR "Este mod solo se compila para Windows x64")
endif()

add_library(${PROJECT_NAME} SHARED
    src/hooks.cpp
    src/ui/EditPopup.cpp
    src/ui/ListPopup.cpp
)

if (NOT DEFINED ENV{GEODE_SDK})
    message(FATAL_ERROR "Define la variable de entorno GEODE_SDK")
endif()

add_subdirectory($ENV{GEODE_SDK} ${CMAKE_CURRENT_BINARY_DIR}/geode)
setup_geode_mod(${PROJECT_NAME})
