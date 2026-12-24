cmake_minimum_required(VERSION 3.10)
project(picotool_vendor)

find_package(ament_cmake REQUIRED)
find_package(ament_cmake_vendor_package REQUIRED)

find_package(picotool 2.3 QUIET)

ament_vendor(picotool_vendor
  SATISFIED ${picotool_FOUND}
  VCS_URL https://github.com/raspberrypi/picotool
  VCS_VERSION 2.3.1
)

ament_package()
