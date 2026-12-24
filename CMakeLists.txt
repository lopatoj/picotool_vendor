cmake_minimum_required(VERSION 3.10)
project(picotool_vendor)

find_package(ament_cmake REQUIRED)
find_package(ament_cmake_vendor_package REQUIRED)


include(FetchContent)
FetchContent_Declare(pico_sdk
  GIT_REPOSITORY https://github.com/raspberrypi/pico-sdk
  GIT_TAG        2.3.1
  GIT_SUBMODULES ""
  SOURCE_SUBDIR  _none_)
FetchContent_MakeAvailable(pico_sdk)

find_package(picotool 2.3 QUIET)

ament_vendor(picotool_vendor
  SATISFIED ${picotool_FOUND}
  VCS_URL https://github.com/raspberrypi/picotool
  VCS_VERSION 2.3.1
  CMAKE_ARGS  -DPICO_SDK_PATH=${pico_sdk_SOURCE_DIR}
)

ament_package()
