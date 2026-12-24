cmake_minimum_required(VERSION 3.10)
project(picotool_vendor)

find_package(ament_cmake REQUIRED)
find_package(ament_cmake_vendor_package REQUIRED)

include(ExternalProject)

set(PICO_SDK_DIR ${CMAKE_CURRENT_BINARY_DIR}/pico_sdk-src)
ExternalProject_Add(pico_sdk
  GIT_REPOSITORY    https://github.com/raspberrypi/pico-sdk
  GIT_TAG           2.3.1
  GIT_SHALLOW       TRUE
  GIT_SUBMODULES    ""
  SOURCE_DIR        ${PICO_SDK_DIR}
  UPDATE_DISCONNECTED TRUE
  CONFIGURE_COMMAND ""
  BUILD_COMMAND     ""
  INSTALL_COMMAND   ""
)

find_program(PICOTOOL_EXECUTABLE picotool)
if(PICOTOOL_EXECUTABLE)
  set(PICOTOOL_SATISFIED TRUE)
else()
  set(PICOTOOL_SATISFIED FALSE)
endif()

find_package(PkgConfig REQUIRED)
pkg_check_modules(LIBUSB REQUIRED libusb-1.0)
ament_vendor(picotool_vendor
  VCS_URL     https://github.com/raspberrypi/picotool.git
  VCS_VERSION 2.3.1
  SATISFIED   ${PICOTOOL_SATISFIED}
  CMAKE_ARGS  -DPICO_SDK_PATH=${PICO_SDK_DIR}
)

if(TARGET picotool_vendor)
  add_dependencies(picotool_vendor pico_sdk)
endif()

ament_package()
