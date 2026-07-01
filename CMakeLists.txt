cmake_minimum_required(VERSION 3.28...3.30)
project(obs-nvenc-test)
add_executable(obs-nvenc-test)

target_sources(obs-nvenc-test PRIVATE obs-nvenc-test.cpp)

set_target_properties(obs-nvenc-test PROPERTIES FOLDER plugins/obs-nvenc)
