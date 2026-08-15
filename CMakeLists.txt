cmake_minimum_required (VERSION 3.10)

set(WC_TAG_GLOB "release-*" CACHE STRING "Git tag glob pattern to match against")
message(STATUS "Overriding default WC_TAG_GLOB: ${WC_TAG_GLOB}")

list(APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/cmake/modules)

project(CRCpp VERSION 1.2.2.0)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
if(EXTRA_VERBOSE)
    set(CMAKE_VERBOSE_MAKEFILE ON)
endif()

find_package(GitInfo REQUIRED)
git_wc_info(${PROJECT_SOURCE_DIR} CRC)

if(EXTRA_VERBOSE)
    message(STATUS "GIT_WC_INFO:")
    message(STATUS "  WC_REVISION_HASH:     ${CRC_WC_REVISION_HASH}")
    message(STATUS "  WC_REVISION:          ${CRC_WC_REVISION}")
    message(STATUS "  WC_REVISION_NAME:     ${CRC_WC_REVISION_NAME}")
    message(STATUS "  WC_URL:               ${CRC_WC_URL}")
    message(STATUS "  WC_ROOT:              ${CRC_WC_ROOT}")
    message(STATUS "  WC_LAST_CHANGED_DATE: ${CRC_WC_LAST_CHANGED_DATE}")
    message(STATUS "  WC_LATEST_TAG:        ${CRC_WC_LATEST_TAG}")
    message(STATUS "  WC_LATEST_TAG_LONG:   ${CRC_WC_LATEST_TAG_LONG}")
endif()

git_version_info(NAME)
message(STATUS "Configuring NAME version: ${NAME_VERSION} "
               "(${NAME_VERSION_MAJOR}.${NAME_VERSION_MINOR}"
               ".${NAME_VERSION_PATCH}.${NAME_VERSION_TWEAK})")

if(DEV_VERSION_FORMAT)
    set(GIT_VERSION "${CRC_WC_LATEST_TAG_LONG}")
else()
    set(GIT_VERSION "${NAME_VERSION_MAJOR}.${NAME_VERSION_MINOR}.${NAME_VERSION_PATCH}.${NAME_VERSION_TWEAK}")
endif()

# If a GIT_VERSION exists, use it as the version
if(GIT_VERSION)
    set(PROJECT_VERSION "${GIT_VERSION}")
    message(STATUS "Using ${PROJECT_NAME} version from git: ${PROJECT_VERSION}")
else()
    message(STATUS "Git version not found. Using default project version: ${PROJECT_VERSION}")
endif()

include(CMakePackageConfigHelpers)
include(GNUInstallDirs)

# Build type
if (NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "RELEASE")
endif ()

# Build options
option(BUILD_DOC "Build documentation" OFF)
option(BUILD_TEST "Build test" ON)

# Compiler options
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(DEV_VERSION_FORMAT)
    add_compile_definitions(DEV_VERSION_FORMAT)
endif()
# Header file(s)
add_library(${PROJECT_NAME} INTERFACE)
target_include_directories(${PROJECT_NAME} SYSTEM INTERFACE ${CMAKE_CURRENT_SOURCE_DIR}/inc)

# pkg-config configuration file
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/cmake/CRCpp.pc.in
    ${CMAKE_CURRENT_BINARY_DIR}/CRCpp.pc
    @ONLY)

# CMake configuration files
configure_package_config_file(
    cmake/CRCppConfig.cmake.in
    "${CMAKE_CURRENT_BINARY_DIR}/CRCppConfig.cmake"
    INSTALL_DESTINATION "${CMAKE_INSTALL_DATADIR}/cmake/crcpp")
write_basic_package_version_file(CRCppConfigVersion.cmake
                                 VERSION ${PACKAGE_VERSION}
                                 COMPATIBILITY SameMajorVersion
                                 ARCH_INDEPENDENT)

# Installation
install(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/inc/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(FILES
          ${CMAKE_CURRENT_BINARY_DIR}/CRCpp.pc
        DESTINATION ${CMAKE_INSTALL_DATADIR}/pkgconfig)
install(FILES
	  ${CMAKE_CURRENT_BINARY_DIR}/CRCppConfig.cmake
	  ${CMAKE_CURRENT_BINARY_DIR}/CRCppConfigVersion.cmake
	DESTINATION ${CMAKE_INSTALL_DATADIR}/cmake/crcpp)

# Documentation
if (BUILD_DOC)
    find_package(Doxygen)
    if (DOXYGEN_FOUND)
        set(DOXYGEN_GENERATE_HTML YES)
        add_custom_target(doxygen
                          COMMAND ${DOXYGEN_EXECUTABLE} Doxyfile.dox
                          WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/doxygen)
    else (DOXYGEN_FOUND)
        message("Doxygen must be installed to generate documentation")
    endif (DOXYGEN_FOUND)
endif ()

# Unit tests
if (BUILD_TEST)
    include(CTest)
    add_executable(unittest ${CMAKE_CURRENT_SOURCE_DIR}/test/src/main.cpp)
    set_target_properties(unittest PROPERTIES RUNTIME_OUTPUT_DIRECTORY test/bin)
    target_link_libraries(unittest ${PROJECT_NAME})
    add_test(NAME unittest
             COMMAND unittest
             WORKING_DIRECTORY ${RUNTIME_OUTPUT_DIRECTORY})
    add_custom_target(tests
                      COMMAND ${CMAKE_CTEST_COMMAND}
                      DEPENDS unittest)
endif ()
