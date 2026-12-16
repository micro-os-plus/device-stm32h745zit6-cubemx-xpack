# -----------------------------------------------------------------------------
#
# This file is part of the µOS++ project (https://micro-os-plus.github.io/).
# Copyright (c) 2023-2026 Liviu Ionescu. All rights reserved.
#
# Permission to use, copy, modify, and/or distribute this software for any
# purpose is hereby granted, under the terms of the MIT license.
#
# If a copy of the license was not distributed with this file, it can be
# obtained from https://opensource.org/licenses/mit.
#
# -----------------------------------------------------------------------------

# This file is intended to be used by applications via:
#
# `add_subdirectory("xpacks/@micro-os-plus/device-stm32h745zit6-cubemx")`
#
# This creates libraries that can be linked to a target with:
#
# ~~~
# target_link_libraries(your-target PUBLIC micro-os-plus::device-stm32h745zit6-cubemx-cm7-application)
# target_link_libraries(your-target PUBLIC micro-os-plus::device-stm32h745zit6-cubemx-cm7-drivers)
# target_link_libraries(your-target PUBLIC micro-os-plus::device-stm32h745zit6-cubemx-cm7-startup)
# target_link_libraries(your-target PUBLIC micro-os-plus::device-stm32h745zit6-cubemx-cm7-cmsis)
#
# target_link_libraries(your-target PUBLIC micro-os-plus::device-stm32h745zit6-cubemx-cm7-application-objects-library)
# target_link_libraries(your-target PUBLIC micro-os-plus::device-stm32h745zit6-cubemx-cm7-drivers-objects-library)
# target_link_libraries(your-target PUBLIC micro-os-plus::device-stm32h745zit6-cubemx-cm7-startup-objects-library)
#
# target_link_libraries(your-target PUBLIC micro-os-plus::device-stm32h745zit6-cubemx-cm4-application)
# target_link_libraries(your-target PUBLIC micro-os-plus::device-stm32h745zit6-cubemx-cm4-drivers)
# target_link_libraries(your-target PUBLIC micro-os-plus::device-stm32h745zit6-cubemx-cm4-startup)
# target_link_libraries(your-target PUBLIC micro-os-plus::device-stm32h745zit6-cubemx-cm4-cmsis)
#
# target_link_libraries(your-target PUBLIC micro-os-plus::device-stm32h745zit6-cubemx-cm4-application-objects-library)
# target_link_libraries(your-target PUBLIC micro-os-plus::device-stm32h745zit6-cubemx-cm4-drivers-objects-library)
# target_link_libraries(your-target PUBLIC micro-os-plus::device-stm32h745zit6-cubemx-cm4-startup-objects-library)
# ~~~
#
# The STM32H745 is a dual-core device; the libraries of each core have the
# core name (`cm7` or `cm4`) after the `device-stm32h745zit6-cubemx-` prefix.

# -----------------------------------------------------------------------------

# https://cmake.org/cmake/help/v3.20/
cmake_minimum_required (VERSION 3.20)
project (
  micro-os-plus-device-stm32h745zit6-cubemx
  DESCRIPTION "A source code library with CubeMX code for STM32H745ZIT6"
  LANGUAGES C CXX ASM
)

# To access the optional functions, include the
# `cmake/micro-os-plus-build-helper.cmake` file from the
# `@micro-os-plus/build-helper` package.

if (COMMAND xpack_get_package_name_and_version)
  xpack_get_package_name_and_version (
    "${CMAKE_CURRENT_SOURCE_DIR}/package.json"
  )
  message (
    VERBOSE
    "Processing xpm package ${PACKAGE_JSON_NAME}@${PACKAGE_JSON_VERSION}..."
  )
endif ()

# -----------------------------------------------------------------------------

# Interface libraries are the main targets, which consumers (like embedded
# applications) link against. It defines the public API and properties of the
# library; sources are propagated to and compiled by each consumer.

# They are aliased using namespaced syntax (Project::Target). This is the
# canonical pattern for consumption via target_link_libraries(), whether the
# dependency is added via add_subdirectory(), FetchContent, or an installed
# package via find_package(). Using "::" lets CMake detect an invalid or
# misspelled target name at configure time, rather than silently passing it
# through to the linker as a plain string or flag. Note: alias targets are
# read-only; properties must be set on the underlying target, not on the alias
# itself.

# https://cmake.org/cmake/help/v3.20/command/add_library.html?highlight=interface#interface-libraries
# Visibility keywords: PRIVATE applies to the target itself; INTERFACE passes
# properties up to targets that link against it; PUBLIC does both.

# -----------------------------------------------------------------------------

# The STM32CubeMX project of a dual-core device has a separate subproject for
# each core (`stm32cubemx/CM7` and `stm32cubemx/CM4`), each with its own
# `mx-generated.cmake`, but both define the same targets (`stm32cubemx`,
# `STM32_Drivers`), so they cannot be added with `add_subdirectory()`.
# Instead, the lists defined in the `mx-generated.cmake` file are read and
# evaluated here, with the paths made absolute, into variables that have the
# core name after the `MX_` prefix, for example `MX_CM7_Include_Dirs`.

# Evaluate the lists defined by the `stm32cubemx/<core>/mx-generated.cmake`
# file. The text after the lists (the targets definitions) is ignored.
function (stm32cubemx_read_core_lists core)

  set (core_folder "${CMAKE_CURRENT_LIST_DIR}/stm32cubemx/${core}")
  file (READ "${core_folder}/mx-generated.cmake" content)

  string (FIND "${content}" "# Interface library for includes and symbols" pos)
  if (pos EQUAL -1)
    message (
      FATAL_ERROR "Unexpected format of ${core_folder}/mx-generated.cmake"
    )
  endif ()
  string (SUBSTRING "${content}" 0 ${pos} content)

  string (REGEX REPLACE "cmake_minimum_required[^\n]*" "" content "${content}")
  string (REPLACE "\${CMAKE_CURRENT_SOURCE_DIR}" "${core_folder}" content
                  "${content}"
  )

  cmake_language (EVAL CODE "${content}")

  # The dual-core `mx-generated.cmake` does not list the application headers
  # (`main.h`, `stm32h7xx_hal_conf.h`, ...), which the single-core projects
  # list first.
  list (PREPEND MX_Include_Dirs "${core_folder}/Core/Inc")

  # Rename the variables and pass them to the caller.
  set (
    MX_${core}_Include_Dirs
    ${MX_Include_Dirs}
    PARENT_SCOPE
  )
  set (
    MX_${core}_Defines_Syms
    ${MX_Defines_Syms}
    PARENT_SCOPE
  )
  set (
    MX_${core}_Application_Src
    ${MX_Application_Src}
    PARENT_SCOPE
  )
  set (
    MX_${core}_Drivers_Src
    ${STM32_Drivers_Src}
    PARENT_SCOPE
  )

endfunction ()

# -----------------------------------------------------------------------------

# =============================================================================
# The CM7 core.

stm32cubemx_read_core_lists (CM7)

# Collect the CubeMX-generated include folders that contain `/CMSIS/` in
# `MX_CM7_CMSIS_Include_Dirs`.

set (MX_CM7_CMSIS_Include_Dirs ${MX_CM7_Include_Dirs})
list (FILTER MX_CM7_CMSIS_Include_Dirs INCLUDE REGEX "/CMSIS/")

# Collect the device definitions (`STM32*xx`, `CORE_*`) in
# `MX_CM7_CMSIS_Defines_Syms`; the HAL definitions (`USE_HAL_DRIVER`,
# `USE_PWR_DIRECT_SMPS_SUPPLY`, `DEBUG`) are not included, so that the CMSIS
# library does not pull in the HAL headers.
set (MX_CM7_CMSIS_Defines_Syms ${MX_CM7_Defines_Syms})
list (FILTER MX_CM7_CMSIS_Defines_Syms INCLUDE REGEX "^(STM32|CORE_)")

# Collect the CubeMX-generated `sysmem.c`, `syscalls.c` and `startup_*.s` files
# in `MX_CM7_Startup_Src`. `stm32*_it.c` is excluded from all the libraries; the
# application must define the handlers, as described in
# `maintenance/docs/README-CUBEMX.md`.
set (MX_CM7_Startup_Src ${MX_CM7_Application_Src})
list (FILTER MX_CM7_Startup_Src INCLUDE REGEX
      "/(sysmem\\.c|syscalls\\.c|startup_[^/]*\\.s)$"
)

# Remove them from `MX_CM7_Application_Src`, since
# equivalent functionality is provided by µOS++ packages.

list (FILTER MX_CM7_Application_Src EXCLUDE REGEX "/sysmem\\.c$")
list (FILTER MX_CM7_Application_Src EXCLUDE REGEX "/syscalls\\.c$")
list (FILTER MX_CM7_Application_Src EXCLUDE REGEX "/startup_[^/]*\\.s$")
list (FILTER MX_CM7_Application_Src EXCLUDE REGEX "/stm32[^/]*_it\\.c$")

# -----------------------------------------------------------------------------
# Define the device-stm32h745zit6-cubemx-cm7-cmsis interface library.

# Note: It cannot be a static library, since it makes extensive use of `weak` symbols.
add_library (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-cmsis-interface INTERFACE
  EXCLUDE_FROM_ALL
)

# -----------------------------------------------------------------------------

target_include_directories (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-cmsis-interface
  INTERFACE ${MX_CM7_CMSIS_Include_Dirs}
)

target_sources (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-cmsis-interface INTERFACE
)

target_compile_definitions (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-cmsis-interface
  INTERFACE ${MX_CM7_CMSIS_Defines_Syms}
)

target_link_libraries (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-cmsis-interface INTERFACE
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (
    micro-os-plus-device-stm32h745zit6-cubemx-cm7-cmsis-interface
  )
endif ()

# -----------------------------------------------------------------------------

# Aliases.
add_library (
  micro-os-plus::device-stm32h745zit6-cubemx-cm7-cmsis ALIAS
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-cmsis-interface
)
message (
  VERBOSE
  "> micro-os-plus::device-stm32h745zit6-cubemx-cm7-cmsis -> micro-os-plus-device-stm32h745zit6-cubemx-cm7-cmsis-interface"
)

# -----------------------------------------------------------------------------
# Define the device-stm32h745zit6-cubemx-cm7-application interface library.

# Note: It cannot be a static library, since it makes extensive use of `weak` symbols.
add_library (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-interface INTERFACE
  EXCLUDE_FROM_ALL
)

# -----------------------------------------------------------------------------

target_include_directories (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-interface
  INTERFACE ${MX_CM7_Include_Dirs}
)

target_sources (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-interface
  INTERFACE ${MX_CM7_Application_Src}
)

target_compile_definitions (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-interface
  INTERFACE ${MX_CM7_Defines_Syms}
)

target_link_libraries (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-interface
  INTERFACE micro-os-plus::device-stm32h745zit6-cubemx-cm7-cmsis
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (
    micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-interface
  )
endif ()

# -----------------------------------------------------------------------------

# Aliases.
add_library (
  micro-os-plus::device-stm32h745zit6-cubemx-cm7-application ALIAS
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-interface
)
message (
  VERBOSE
  "> micro-os-plus::device-stm32h745zit6-cubemx-cm7-application -> micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-interface"
)

# -----------------------------------------------------------------------------
# Define the device-stm32h745zit6-cubemx-cm7-application objects library.

# Note: It cannot be a static library, since it makes extensive use of `weak` symbols.
add_library (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-objects-library
  OBJECT EXCLUDE_FROM_ALL
)

# -----------------------------------------------------------------------------

target_include_directories (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-objects-library
  PUBLIC ${MX_CM7_Include_Dirs}
)

target_sources (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-objects-library
  PRIVATE ${MX_CM7_Application_Src}
)

target_compile_definitions (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-objects-library
  PUBLIC ${MX_CM7_Defines_Syms}
)

target_link_libraries (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-objects-library
  PRIVATE micro-os-plus::device-stm32h745zit6-cubemx-cm7-cmsis
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (
    micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-objects-library
  )
endif ()

# -----------------------------------------------------------------------------

# Aliases.
add_library (
  micro-os-plus::device-stm32h745zit6-cubemx-cm7-application-objects-library
  ALIAS
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-objects-library
)
message (
  VERBOSE
  "> micro-os-plus::device-stm32h745zit6-cubemx-cm7-application-objects-library -> micro-os-plus-device-stm32h745zit6-cubemx-cm7-application-objects-library"
)

# -----------------------------------------------------------------------------
# Define the stm32cubemx drivers interface library.

add_library (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-interface INTERFACE
  EXCLUDE_FROM_ALL
)

# -----------------------------------------------------------------------------

target_include_directories (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-interface
  INTERFACE ${MX_CM7_Include_Dirs}
)

target_sources (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-interface
  INTERFACE ${MX_CM7_Drivers_Src}
)

target_compile_definitions (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-interface
  INTERFACE ${MX_CM7_Defines_Syms}
)

target_compile_options (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-interface
  INTERFACE # Silence the warnings in the code generated by CubeMX.
            $<$<COMPILE_LANGUAGE:C>:-Wno-bad-function-cast>
            $<$<COMPILE_LANGUAGE:C>:-Wno-nested-externs>
            -Wno-padded
            -Wno-redundant-decls
            -Wno-conversion
            -Wno-duplicated-branches
            -Wno-switch-enum
            -Wno-unused-parameter
            -Wno-switch-default
            -Wno-cast-align
            -Wno-undef
)

target_link_options (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-interface INTERFACE
)

target_link_libraries (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-interface
  INTERFACE micro-os-plus::device-stm32h745zit6-cubemx-cm7-cmsis
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (
    micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-interface
  )
endif ()

# -----------------------------------------------------------------------------

# Aliases.
add_library (
  micro-os-plus::device-stm32h745zit6-cubemx-cm7-drivers ALIAS
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-interface
)
message (
  VERBOSE
  "> micro-os-plus::device-stm32h745zit6-cubemx-cm7-drivers -> micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-interface"
)

# -----------------------------------------------------------------------------
# Define the stm32cubemx drivers objects library.

add_library (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-objects-library OBJECT
  EXCLUDE_FROM_ALL
)

# -----------------------------------------------------------------------------

target_include_directories (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-objects-library
  PUBLIC ${MX_CM7_Include_Dirs}
)

target_sources (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-objects-library
  PRIVATE ${MX_CM7_Drivers_Src}
)

target_compile_definitions (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-objects-library
  PUBLIC ${MX_CM7_Defines_Syms}
)

target_compile_options (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-objects-library
  PRIVATE # Silence the warnings in the code generated by CubeMX.
          $<$<COMPILE_LANGUAGE:C>:-Wno-bad-function-cast>
          $<$<COMPILE_LANGUAGE:C>:-Wno-nested-externs>
          -Wno-padded
          -Wno-redundant-decls
          -Wno-conversion
          -Wno-duplicated-branches
          -Wno-switch-enum
          -Wno-unused-parameter
          -Wno-switch-default
          -Wno-cast-align
          -Wno-undef
)

target_link_options (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-objects-library PRIVATE
)

target_link_libraries (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-objects-library
  PRIVATE micro-os-plus::device-stm32h745zit6-cubemx-cm7-cmsis
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (
    micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-objects-library
  )
endif ()

# -----------------------------------------------------------------------------

# Aliases.
add_library (
  micro-os-plus::device-stm32h745zit6-cubemx-cm7-drivers-objects-library ALIAS
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-objects-library
)
message (
  VERBOSE
  "> micro-os-plus::device-stm32h745zit6-cubemx-cm7-drivers-objects-library -> micro-os-plus-device-stm32h745zit6-cubemx-cm7-drivers-objects-library"
)

# -----------------------------------------------------------------------------
# Define the device-stm32h745zit6-cubemx-cm7-startup interface library.

# Note: It cannot be a static library, since it makes extensive use of `weak` symbols.
add_library (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-interface INTERFACE
  EXCLUDE_FROM_ALL
)

# -----------------------------------------------------------------------------

target_include_directories (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-interface
  INTERFACE ${MX_CM7_Include_Dirs}
)

target_sources (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-interface
  INTERFACE ${MX_CM7_Startup_Src}
)

target_compile_definitions (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-interface
  INTERFACE ${MX_CM7_Defines_Syms}
)

target_link_libraries (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-interface
  INTERFACE micro-os-plus::device-stm32h745zit6-cubemx-cm7-cmsis
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (
    micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-interface
  )
endif ()

# -----------------------------------------------------------------------------

# Aliases.
add_library (
  micro-os-plus::device-stm32h745zit6-cubemx-cm7-startup ALIAS
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-interface
)
message (
  VERBOSE
  "> micro-os-plus::device-stm32h745zit6-cubemx-cm7-startup -> micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-interface"
)

# -----------------------------------------------------------------------------
# Define the device-stm32h745zit6-cubemx-cm7-startup objects library.

# Note: It cannot be a static library, since it makes extensive use of `weak` symbols.
add_library (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-objects-library OBJECT
  EXCLUDE_FROM_ALL
)

# -----------------------------------------------------------------------------

target_include_directories (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-objects-library
  PUBLIC ${MX_CM7_Include_Dirs}
)

target_sources (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-objects-library
  PRIVATE ${MX_CM7_Startup_Src}
)

target_compile_definitions (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-objects-library
  PUBLIC ${MX_CM7_Defines_Syms}
)

target_link_libraries (
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-objects-library
  PRIVATE micro-os-plus::device-stm32h745zit6-cubemx-cm7-cmsis
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (
    micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-objects-library
  )
endif ()

# -----------------------------------------------------------------------------

# Aliases.
add_library (
  micro-os-plus::device-stm32h745zit6-cubemx-cm7-startup-objects-library ALIAS
  micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-objects-library
)
message (
  VERBOSE
  "> micro-os-plus::device-stm32h745zit6-cubemx-cm7-startup-objects-library -> micro-os-plus-device-stm32h745zit6-cubemx-cm7-startup-objects-library"
)

# -----------------------------------------------------------------------------

# =============================================================================
# The CM4 core.

stm32cubemx_read_core_lists (CM4)

# The vector table of the CM4 core is at the beginning of the second flash
# bank. Without this definition, the CubeMX-generated `SystemInit()` points
# VTOR to the first flash bank, which holds the vector table of the CM7 core,
# so all the exceptions and interrupts would use the wrong handlers; with it,
# the table is relocated to `FLASH_BANK2_BASE`
# (see `system_stm32h7xx_dualcore_boot_cm4_cm7.c`).
list (APPEND MX_CM4_Defines_Syms USER_VECT_TAB_ADDRESS)

# Collect the CubeMX-generated include folders that contain `/CMSIS/` in
# `MX_CM4_CMSIS_Include_Dirs`.

set (MX_CM4_CMSIS_Include_Dirs ${MX_CM4_Include_Dirs})
list (FILTER MX_CM4_CMSIS_Include_Dirs INCLUDE REGEX "/CMSIS/")

# Collect the device definitions (`STM32*xx`, `CORE_*`) in
# `MX_CM4_CMSIS_Defines_Syms`; the HAL definitions (`USE_HAL_DRIVER`,
# `USE_PWR_DIRECT_SMPS_SUPPLY`, `DEBUG`) are not included, so that the CMSIS
# library does not pull in the HAL headers.
set (MX_CM4_CMSIS_Defines_Syms ${MX_CM4_Defines_Syms})
list (FILTER MX_CM4_CMSIS_Defines_Syms INCLUDE REGEX "^(STM32|CORE_)")

# Collect the CubeMX-generated `sysmem.c`, `syscalls.c` and `startup_*.s` files
# in `MX_CM4_Startup_Src`. `stm32*_it.c` is excluded from all the libraries; the
# application must define the handlers, as described in
# `maintenance/docs/README-CUBEMX.md`.
set (MX_CM4_Startup_Src ${MX_CM4_Application_Src})
list (FILTER MX_CM4_Startup_Src INCLUDE REGEX
      "/(sysmem\\.c|syscalls\\.c|startup_[^/]*\\.s)$"
)

# Remove them from `MX_CM4_Application_Src`, since
# equivalent functionality is provided by µOS++ packages.

list (FILTER MX_CM4_Application_Src EXCLUDE REGEX "/sysmem\\.c$")
list (FILTER MX_CM4_Application_Src EXCLUDE REGEX "/syscalls\\.c$")
list (FILTER MX_CM4_Application_Src EXCLUDE REGEX "/startup_[^/]*\\.s$")
list (FILTER MX_CM4_Application_Src EXCLUDE REGEX "/stm32[^/]*_it\\.c$")

# -----------------------------------------------------------------------------
# Define the device-stm32h745zit6-cubemx-cm4-cmsis interface library.

# Note: It cannot be a static library, since it makes extensive use of `weak` symbols.
add_library (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-cmsis-interface INTERFACE
  EXCLUDE_FROM_ALL
)

# -----------------------------------------------------------------------------

target_include_directories (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-cmsis-interface
  INTERFACE ${MX_CM4_CMSIS_Include_Dirs}
)

target_sources (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-cmsis-interface INTERFACE
)

target_compile_definitions (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-cmsis-interface
  INTERFACE ${MX_CM4_CMSIS_Defines_Syms}
)

target_link_libraries (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-cmsis-interface INTERFACE
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (
    micro-os-plus-device-stm32h745zit6-cubemx-cm4-cmsis-interface
  )
endif ()

# -----------------------------------------------------------------------------

# Aliases.
add_library (
  micro-os-plus::device-stm32h745zit6-cubemx-cm4-cmsis ALIAS
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-cmsis-interface
)
message (
  VERBOSE
  "> micro-os-plus::device-stm32h745zit6-cubemx-cm4-cmsis -> micro-os-plus-device-stm32h745zit6-cubemx-cm4-cmsis-interface"
)

# -----------------------------------------------------------------------------
# Define the device-stm32h745zit6-cubemx-cm4-application interface library.

# Note: It cannot be a static library, since it makes extensive use of `weak` symbols.
add_library (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-interface INTERFACE
  EXCLUDE_FROM_ALL
)

# -----------------------------------------------------------------------------

target_include_directories (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-interface
  INTERFACE ${MX_CM4_Include_Dirs}
)

target_sources (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-interface
  INTERFACE ${MX_CM4_Application_Src}
)

target_compile_definitions (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-interface
  INTERFACE ${MX_CM4_Defines_Syms}
)

target_link_libraries (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-interface
  INTERFACE micro-os-plus::device-stm32h745zit6-cubemx-cm4-cmsis
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (
    micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-interface
  )
endif ()

# -----------------------------------------------------------------------------

# Aliases.
add_library (
  micro-os-plus::device-stm32h745zit6-cubemx-cm4-application ALIAS
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-interface
)
message (
  VERBOSE
  "> micro-os-plus::device-stm32h745zit6-cubemx-cm4-application -> micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-interface"
)

# -----------------------------------------------------------------------------
# Define the device-stm32h745zit6-cubemx-cm4-application objects library.

# Note: It cannot be a static library, since it makes extensive use of `weak` symbols.
add_library (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-objects-library
  OBJECT EXCLUDE_FROM_ALL
)

# -----------------------------------------------------------------------------

target_include_directories (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-objects-library
  PUBLIC ${MX_CM4_Include_Dirs}
)

target_sources (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-objects-library
  PRIVATE ${MX_CM4_Application_Src}
)

target_compile_definitions (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-objects-library
  PUBLIC ${MX_CM4_Defines_Syms}
)

target_link_libraries (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-objects-library
  PRIVATE micro-os-plus::device-stm32h745zit6-cubemx-cm4-cmsis
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (
    micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-objects-library
  )
endif ()

# -----------------------------------------------------------------------------

# Aliases.
add_library (
  micro-os-plus::device-stm32h745zit6-cubemx-cm4-application-objects-library
  ALIAS
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-objects-library
)
message (
  VERBOSE
  "> micro-os-plus::device-stm32h745zit6-cubemx-cm4-application-objects-library -> micro-os-plus-device-stm32h745zit6-cubemx-cm4-application-objects-library"
)

# -----------------------------------------------------------------------------
# Define the stm32cubemx drivers interface library.

add_library (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-interface INTERFACE
  EXCLUDE_FROM_ALL
)

# -----------------------------------------------------------------------------

target_include_directories (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-interface
  INTERFACE ${MX_CM4_Include_Dirs}
)

target_sources (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-interface
  INTERFACE ${MX_CM4_Drivers_Src}
)

target_compile_definitions (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-interface
  INTERFACE ${MX_CM4_Defines_Syms}
)

target_compile_options (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-interface
  INTERFACE # Silence the warnings in the code generated by CubeMX.
            $<$<COMPILE_LANGUAGE:C>:-Wno-bad-function-cast>
            $<$<COMPILE_LANGUAGE:C>:-Wno-nested-externs>
            -Wno-padded
            -Wno-redundant-decls
            -Wno-conversion
            -Wno-duplicated-branches
            -Wno-switch-enum
            -Wno-unused-parameter
            -Wno-switch-default
            -Wno-cast-align
            -Wno-undef
)

target_link_options (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-interface INTERFACE
)

target_link_libraries (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-interface
  INTERFACE micro-os-plus::device-stm32h745zit6-cubemx-cm4-cmsis
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (
    micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-interface
  )
endif ()

# -----------------------------------------------------------------------------

# Aliases.
add_library (
  micro-os-plus::device-stm32h745zit6-cubemx-cm4-drivers ALIAS
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-interface
)
message (
  VERBOSE
  "> micro-os-plus::device-stm32h745zit6-cubemx-cm4-drivers -> micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-interface"
)

# -----------------------------------------------------------------------------
# Define the stm32cubemx drivers objects library.

add_library (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-objects-library OBJECT
  EXCLUDE_FROM_ALL
)

# -----------------------------------------------------------------------------

target_include_directories (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-objects-library
  PUBLIC ${MX_CM4_Include_Dirs}
)

target_sources (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-objects-library
  PRIVATE ${MX_CM4_Drivers_Src}
)

target_compile_definitions (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-objects-library
  PUBLIC ${MX_CM4_Defines_Syms}
)

target_compile_options (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-objects-library
  PRIVATE # Silence the warnings in the code generated by CubeMX.
          $<$<COMPILE_LANGUAGE:C>:-Wno-bad-function-cast>
          $<$<COMPILE_LANGUAGE:C>:-Wno-nested-externs>
          -Wno-padded
          -Wno-redundant-decls
          -Wno-conversion
          -Wno-duplicated-branches
          -Wno-switch-enum
          -Wno-unused-parameter
          -Wno-switch-default
          -Wno-cast-align
          -Wno-undef
)

target_link_options (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-objects-library PRIVATE
)

target_link_libraries (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-objects-library
  PRIVATE micro-os-plus::device-stm32h745zit6-cubemx-cm4-cmsis
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (
    micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-objects-library
  )
endif ()

# -----------------------------------------------------------------------------

# Aliases.
add_library (
  micro-os-plus::device-stm32h745zit6-cubemx-cm4-drivers-objects-library ALIAS
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-objects-library
)
message (
  VERBOSE
  "> micro-os-plus::device-stm32h745zit6-cubemx-cm4-drivers-objects-library -> micro-os-plus-device-stm32h745zit6-cubemx-cm4-drivers-objects-library"
)

# -----------------------------------------------------------------------------
# Define the device-stm32h745zit6-cubemx-cm4-startup interface library.

# Note: It cannot be a static library, since it makes extensive use of `weak` symbols.
add_library (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-interface INTERFACE
  EXCLUDE_FROM_ALL
)

# -----------------------------------------------------------------------------

target_include_directories (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-interface
  INTERFACE ${MX_CM4_Include_Dirs}
)

target_sources (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-interface
  INTERFACE ${MX_CM4_Startup_Src}
)

target_compile_definitions (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-interface
  INTERFACE ${MX_CM4_Defines_Syms}
)

target_link_libraries (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-interface
  INTERFACE micro-os-plus::device-stm32h745zit6-cubemx-cm4-cmsis
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (
    micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-interface
  )
endif ()

# -----------------------------------------------------------------------------

# Aliases.
add_library (
  micro-os-plus::device-stm32h745zit6-cubemx-cm4-startup ALIAS
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-interface
)
message (
  VERBOSE
  "> micro-os-plus::device-stm32h745zit6-cubemx-cm4-startup -> micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-interface"
)

# -----------------------------------------------------------------------------
# Define the device-stm32h745zit6-cubemx-cm4-startup objects library.

# Note: It cannot be a static library, since it makes extensive use of `weak` symbols.
add_library (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-objects-library OBJECT
  EXCLUDE_FROM_ALL
)

# -----------------------------------------------------------------------------

target_include_directories (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-objects-library
  PUBLIC ${MX_CM4_Include_Dirs}
)

target_sources (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-objects-library
  PRIVATE ${MX_CM4_Startup_Src}
)

target_compile_definitions (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-objects-library
  PUBLIC ${MX_CM4_Defines_Syms}
)

target_link_libraries (
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-objects-library
  PRIVATE micro-os-plus::device-stm32h745zit6-cubemx-cm4-cmsis
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (
    micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-objects-library
  )
endif ()

# -----------------------------------------------------------------------------

# Aliases.
add_library (
  micro-os-plus::device-stm32h745zit6-cubemx-cm4-startup-objects-library ALIAS
  micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-objects-library
)
message (
  VERBOSE
  "> micro-os-plus::device-stm32h745zit6-cubemx-cm4-startup-objects-library -> micro-os-plus-device-stm32h745zit6-cubemx-cm4-startup-objects-library"
)

# -----------------------------------------------------------------------------
