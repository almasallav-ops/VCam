cmake_minimum_required(VERSION 3.22.1)
project(vcam-engine CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(FFMPEG_ROOT ${CMAKE_SOURCE_DIR}/../prebuilt/ffmpeg/${ANDROID_ABI})
set(LOG_ROOT    ${CMAKE_SOURCE_DIR}/../prebuilt/liblog)

# ---------- Motor compartido: lo usan HIDL y AIDL ----------
add_library(vcam_core STATIC
    vcam_config.cpp
    frame_processor.cpp
    video_source.cpp
)
target_include_directories(vcam_core PUBLIC
    ${CMAKE_SOURCE_DIR}/include
    ${FFMPEG_ROOT}/include
)
target_compile_options(vcam_core PRIVATE -O2 -fno-exceptions)
target_link_libraries(vcam_core
    PUBLIC
    ${FFMPEG_ROOT}/lib/libavformat.so
    ${FFMPEG_ROOT}/lib/libavcodec.so
    ${FFMPEG_ROOT}/lib/libswscale.so
    ${FFMPEG_ROOT}/lib/libavutil.so
    log
)

add_library(gralloc_access STATIC gralloc_access.cpp)
target_include_directories(gralloc_access PUBLIC ${CMAKE_SOURCE_DIR}/include)
target_link_libraries(gralloc_access PUBLIC libnativewindow)

# ---------- Binario provider AIDL (Android 13-16) ----------
# DESABILITADO: precisa de headers do Android SDK que não temos
# Para Android 11, usamos o HIDL (ver hal_wrapper_hidl.cpp)
# file(GLOB_RECURSE AIDL_SOURCES "${CMAKE_SOURCE_DIR}/aidl_gen/src/*.cpp")
# add_executable(vcam_provider_aidl ...)

# ---------- Biblioteca compartilhada HIDL (Android 10-12) ----------
add_library(vcam_hidl SHARED
    hal_wrapper_hidl.cpp
)
target_link_libraries(vcam_hidl
    vcam_core
    log
)
target_include_directories(vcam_hidl PRIVATE
    ${CMAKE_SOURCE_DIR}/include
    ${FFMPEG_ROOT}/include
)
target_compile_options(vcam_hidl PRIVATE -O2 -Wall -Wno-error)