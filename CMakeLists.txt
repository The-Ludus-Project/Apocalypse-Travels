cmake_minimum_required(VERSION 3.29)

project(Apocalypse_Travels LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
include(CTest)

# Resolve the shared Ludus SDK. The CLI/Editor supply LUDUS_SDK_PREFIX via the
# generated preset; no engine source is compiled by this project (P01/P12).
find_package(Ludus CONFIG REQUIRED)
if(DEFINED LUDUS_PROJECT_SDK_FLAVOR AND NOT Ludus_BUILD_FLAVOR STREQUAL LUDUS_PROJECT_SDK_FLAVOR)
    message(FATAL_ERROR "Select the ${LUDUS_PROJECT_SDK_FLAVOR} Ludus SDK for this preset")
endif()
if(MSVC)
    set(CMAKE_CXX23_STANDARD_COMPILE_OPTION "-std:c++23preview")
    string(REGEX REPLACE "(^| )[/-]EHsc( |$)" " " CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS}")
endif()

add_executable(Apocalypse_Travels src/main.cpp)
target_link_libraries(Apocalypse_Travels PRIVATE Ludus::FoundationBase)

# Apply the supported application compile/link policy (C++23, no exceptions)
# without importing engine build warnings or private targets.
if(NOT COMMAND ludus_apply_app_policy)
    message(FATAL_ERROR "The selected SDK lacks the supported Ludus application policy helper")
endif()
ludus_apply_app_policy(Apocalypse_Travels)

# Visual Studio starts and debugs this target (F5) in the project directory.
# VS Code's tracked launch.json debugs the CMake Tools launch target there too.
set_property(DIRECTORY PROPERTY VS_STARTUP_PROJECT Apocalypse_Travels)
set_target_properties(Apocalypse_Travels PROPERTIES VS_DEBUGGER_WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}")

# Install the game and any SDK runtime it loads beside the executable.
include(GNUInstallDirs)
install(TARGETS Apocalypse_Travels RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}" BUNDLE DESTINATION .)
if(COMMAND ludus_install_d3d12_agility_runtime)
    ludus_install_d3d12_agility_runtime(Apocalypse_Travels "${CMAKE_INSTALL_BINDIR}")
endif()

if(BUILD_TESTING)
    add_test(NAME version_query COMMAND $<TARGET_FILE:Apocalypse_Travels>)
    set_tests_properties(version_query PROPERTIES TIMEOUT 20)
endif()
