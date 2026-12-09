cmake_minimum_required(VERSION 3.22.1)
project("camswap-native-hook" LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(DOBBY_PREBUILT_DIR ${CMAKE_CURRENT_SOURCE_DIR}/prebuilt_dobby)
add_library(dobby STATIC IMPORTED)
set_target_properties(dobby PROPERTIES
    IMPORTED_LOCATION ${DOBBY_PREBUILT_DIR}/${ANDROID_ABI}/libdobby.a
)

add_library(camswap-native-hook SHARED
    native_audio_hook.cpp
    pcm_bridge.cpp
    hook_aaudio.cpp
    hook_opensles.cpp
)

target_include_directories(camswap-native-hook PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${DOBBY_PREBUILT_DIR}/include
)

target_link_libraries(camswap-native-hook
    dobby
    log
    dl
    android
    OpenSLES
)

add_library(cs_camserver SHARED
    camserver_hook.cpp
    graphic_buffer_bridge.cpp
)

target_include_directories(cs_camserver PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${DOBBY_PREBUILT_DIR}/include
)

target_link_libraries(cs_camserver
    dobby
    log
    dl
    android
)

add_executable(cs_injector
    cs_injector.cpp
)

set_target_properties(cs_injector PROPERTIES
    OUTPUT_NAME "libcs_injector.so"
)

target_link_libraries(cs_injector
    log
    dl
)

add_executable(cs_daemon
    cs_daemon.cpp
)

set_target_properties(cs_daemon PROPERTIES
    OUTPUT_NAME "libcs_daemon.so"
)

target_link_libraries(cs_daemon
    log
    dl
)
