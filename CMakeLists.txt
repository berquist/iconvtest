cmake_minimum_required(VERSION 3.23)
project(iconvtest LANGUAGES C)

set(CMAKE_EXPORT_COMPILE_COMMANDS 1)

include(GNUInstallDirs)

find_package(Iconv REQUIRED)
add_executable(iconvtest iconvtest.c)
target_link_libraries(iconvtest Iconv::Iconv)
install(TARGETS iconvtest)
