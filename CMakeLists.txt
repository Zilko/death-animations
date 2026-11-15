cmake_minimum_required(VERSION 3.21)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
if ("${CMAKE_SYSTEM_NAME}" STREQUAL "iOS" OR IOS)
    set(CMAKE_OSX_ARCHITECTURES "arm64")
else()
    set(CMAKE_OSX_ARCHITECTURES "arm64;x86_64")
endif()
set(CMAKE_CXX_VISIBILITY_PRESET hidden)

project(DeathAnimations VERSION 1.0.0)

file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS src/*.cpp)
add_library(${PROJECT_NAME} SHARED ${SOURCES})

if (NOT DEFINED ENV{GEODE_SDK})
    message(FATAL_ERROR "Unable to find Geode SDK! Please define GEODE_SDK environment variable to point to Geode")
else()
    message(STATUS "Found Geode: $ENV{GEODE_SDK}")
endif()

add_subdirectory($ENV{GEODE_SDK} ${CMAKE_CURRENT_BINARY_DIR}/geode)

CPMAddPackage("gh:xiph/ogg#v1.3.6")
CPMAddPackage("gh:xiph/opus#v1.5.2")

set(OP_DISABLE_HTTP ON CACHE BOOL "" FORCE)
set(OP_DISABLE_DOCS ON CACHE BOOL "" FORCE)
set(OP_DISABLE_EXAMPLES ON CACHE BOOL "" FORCE)

CPMAddPackage(
    NAME opusfile
    GITHUB_REPOSITORY xiph/opusfile
    GIT_TAG 8890ea3
    DOWNLOAD_ONLY YES
)

if(opusfile_ADDED)
    file(READ "${opusfile_SOURCE_DIR}/CMakeLists.txt" _opusfile_cmake)
    
    string(REPLACE
        "-std=c89>"
        "$<$<NOT:$<PLATFORM_ID:Windows>>:-std=c89>>"
        _opusfile_cmake "${_opusfile_cmake}"
    )
    string(REPLACE
        "-pedantic>"
        "$<$<NOT:$<PLATFORM_ID:Windows>>:-pedantic>>"
        _opusfile_cmake "${_opusfile_cmake}"
    )
    
    file(WRITE "${opusfile_SOURCE_DIR}/CMakeLists.txt" "${_opusfile_cmake}")

    file(READ "${opusfile_SOURCE_DIR}/src/stream.c" _opusfile_stream)
    
    if(NOT _opusfile_stream MATCHES "fp=_fdopen")
        string(REPLACE
            "fp=fdopen(_fd,_mode);"
            "#ifdef _WIN32
                fp=_fdopen(_fd,_mode);
            #else
                fp=fdopen(_fd,_mode);
            #endif"
            _opusfile_stream
            "${_opusfile_stream}"
        )

        file(WRITE "${opusfile_SOURCE_DIR}/src/stream.c" "${_opusfile_stream}")

    endif()

    add_subdirectory("${opusfile_SOURCE_DIR}" "${opusfile_BINARY_DIR}")
endif()

CPMAddPackage("gh:undefined06855/gd-render-texture#8f319a8")

target_link_libraries(${PROJECT_NAME} ogg opus opusfile gd-render-texture)

target_include_directories(${PROJECT_NAME} PRIVATE
    "${CMAKE_BINARY_DIR}/_deps/ogg-src/include"
    "${CMAKE_BINARY_DIR}/_deps/opus-src/include"
    "${CMAKE_BINARY_DIR}/_deps/opusfile-src/include"
)

target_include_directories(${PROJECT_NAME} PRIVATE src/)
setup_geode_mod(${PROJECT_NAME})
