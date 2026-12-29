cmake_minimum_required(VERSION 3.19)
project(webrtc)

if(LINUX)
    # Used for Linux sysroot installation
    find_package(Python3 REQUIRED COMPONENTS Interpreter)
endif()

FILE(WRITE ${CMAKE_CURRENT_BINARY_DIR}/pseudo.hxx
"template<class T> class pseudo{}\n")
FILE(WRITE ${CMAKE_CURRENT_BINARY_DIR}/pseudo.cxx
"static void pseudo(void){}\n")

add_library(${PROJECT_NAME} STATIC pseudo.cxx pseudo.hxx)

set(CUSTOM_LIBCXX false)

if(LINUX)
    # All Linux targets build against webrtc's bundled libc++, matching the
    # x86_64 configuration proven in production. The arm sysroots' libstdc++
    # (Debian bullseye, GCC 10) predates the C++20 library features newer
    # webrtc branches use; the sysroot stays for the glibc floor only.
    set(CUSTOM_LIBCXX true)
endif()

if(NOT DEFINED TARGET_CPU)
    if(CMAKE_SIZEOF_VOID_P EQUAL 4)
        set(TARGET_CPU "x86")
    elseif(CMAKE_SIZEOF_VOID_P EQUAL 8)
        set(TARGET_CPU "x64")
    endif()

    if(${CMAKE_SYSTEM_PROCESSOR} MATCHES "^arm.*$")
        set(TARGET_CPU "${CMAKE_SYSTEM_PROCESSOR}")
    endif()
endif()

if(NOT DEFINED WEBRTC_BRANCH)
    set(WEBRTC_BRANCH "master")
endif()

if(NOT DEFINED WEBRTC_SRC_DIR)
    if (DEFINED ENV{WEBRTC_CHECKOUT_FOLDER})
        set(WEBRTC_SRC_DIR "$ENV{WEBRTC_CHECKOUT_FOLDER}")
    else()
        set(WEBRTC_SRC_DIR "${CMAKE_CURRENT_LIST_DIR}/webrtc-source")
    endif()
    file(MAKE_DIRECTORY "${WEBRTC_SRC_DIR}")
endif()

if(NOT DEFINED WEBRTC_INSTALL_DIR)
    set(WEBRTC_INSTALL_DIR "${WEBRTC_SRC_DIR}/build")
endif()

if(WIN32)
    set(ENV{DEPOT_TOOLS_WIN_TOOLCHAIN} 0)
    set(SHELLCOMMAND cmd /c )
    set(WEBRTC_LIB webrtc.lib)
    set(PATH_SEP ";")
elseif(UNIX)
    set(WEBRTC_LIB libwebrtc.a)
    set(PATH_SEP ":")
endif()

function(execute_command)
    cmake_parse_arguments(CMD_ARGS "" "WORKING_DIRECTORY" "COMMAND" ${ARGN})

    execute_process(
        COMMAND ${SHELLCOMMAND} ${CMD_ARGS_COMMAND}
        WORKING_DIRECTORY "${CMD_ARGS_WORKING_DIRECTORY}"
        COMMAND_ERROR_IS_FATAL ANY
    )
endfunction()

function(sysroot_install)
    message(STATUS "Installing sysroot")

    if(EXISTS "${WEBRTC_INSTALL_DIR}/lib/${WEBRTC_LIB}")
        set(SCRIPT_PATH "${CMAKE_CURRENT_SOURCE_DIR}/linux/sysroot")
    else()
        set(SCRIPT_PATH "${WEBRTC_SRC_DIR}/src/build/linux/sysroot_scripts")
    endif()

    execute_process(
        COMMAND ${Python3_EXECUTABLE} install-sysroot.py --arch=${TARGET_CPU}
        WORKING_DIRECTORY "${SCRIPT_PATH}"
        COMMAND_ERROR_IS_FATAL ANY
    )

    message(STATUS "Sysroot script path: ${SCRIPT_PATH}")
endfunction()

file(TO_CMAKE_PATH "${WEBRTC_SRC_DIR}" WEBRTC_SRC_DIR)

set(WEBRTC_DIR ${WEBRTC_SRC_DIR})
set(WEBRTC_SRC ${WEBRTC_DIR}/src)
set(WEBRTC_BUILD out/${TARGET_CPU})
set(WEBRTC_LIB_PATH ${WEBRTC_SRC}/${WEBRTC_BUILD}/obj/${WEBRTC_LIB})
set(WEBRTC_LIB_PATH_INSTALLED ${WEBRTC_INSTALL_DIR}/lib/${WEBRTC_LIB})

file(TO_CMAKE_PATH "${WEBRTC_DIR}" WEBRTC_DIR)
file(TO_CMAKE_PATH "${WEBRTC_INSTALL_DIR}" WEBRTC_INSTALL_DIR)
file(TO_CMAKE_PATH "${WEBRTC_LIB_PATH}" WEBRTC_LIB_PATH)
file(TO_CMAKE_PATH "${WEBRTC_LIB_PATH_INSTALLED}" WEBRTC_LIB_PATH_INSTALLED)

message(STATUS "WebRTC checkout path: ${WEBRTC_DIR}")
message(STATUS "WebRTC checkout branch: ${WEBRTC_BRANCH}")
message(STATUS "WebRTC target: ${SOURCE_TARGET} ${TARGET_CPU}")
message(STATUS "WebRTC build type: ${CMAKE_BUILD_TYPE}")
message(STATUS "WebRTC use custom libcxx: ${CUSTOM_LIBCXX}")
message(STATUS "WebRTC install path: ${WEBRTC_INSTALL_DIR}")


if(EXISTS "${WEBRTC_LIB_PATH_INSTALLED}")
    set(TARGET_INC_DIR ${WEBRTC_INSTALL_DIR}/include)
    set(TARGET_LINK_LIB ${WEBRTC_LIB_PATH_INSTALLED})
    set(TARGET_LIB_DIR ${WEBRTC_INSTALL_DIR}/lib)
    set(TARGET_LIBCPP_BUILDTOOLS_INC_DIR ${TARGET_INC_DIR}/third_party/libc++/)
    set(TARGET_LIBCPP_INC_DIR ${TARGET_INC_DIR}/third_party/libc++/include)
    set(TARGET_LIBCPP_ABI_INC_DIR ${TARGET_INC_DIR}/third_party/libc++abi/include)
else()
    set(TARGET_INC_DIR ${WEBRTC_SRC})
    set(TARGET_LINK_LIB ${WEBRTC_LIB_PATH})
    set(TARGET_LIB_DIR ${WEBRTC_SRC}/${WEBRTC_BUILD}/obj)
    set(TARGET_LIBCPP_BUILDTOOLS_INC_DIR ${WEBRTC_SRC}/buildtools/third_party/libc++/)
    set(TARGET_LIBCPP_INC_DIR ${WEBRTC_SRC}/third_party/libc++/src/include)
    set(TARGET_LIBCPP_ABI_INC_DIR ${WEBRTC_SRC}/third_party/libc++abi/src/include)
endif()

if(LINUX)
    target_include_directories(${PROJECT_NAME} PUBLIC ${TARGET_LIBCPP_BUILDTOOLS_INC_DIR})
    target_include_directories(${PROJECT_NAME} SYSTEM PUBLIC ${TARGET_LIBCPP_INC_DIR} ${TARGET_LIBCPP_ABI_INC_DIR})

    target_link_directories(${PROJECT_NAME} PUBLIC "${TARGET_LIB_DIR}")
endif()

target_include_directories(${PROJECT_NAME}
    PUBLIC
        ${TARGET_INC_DIR}
        ${TARGET_INC_DIR}/third_party/abseil-cpp
)
target_link_libraries(${PROJECT_NAME} ${TARGET_LINK_LIB})

if(APPLE)
    target_include_directories(${PROJECT_NAME}
        PUBLIC
            ${TARGET_INC_DIR}/sdk/objc
            ${TARGET_INC_DIR}/sdk/objc/base
    )
    target_compile_definitions(${PROJECT_NAME} PUBLIC WEBRTC_MAC WEBRTC_POSIX)
    target_link_libraries(${PROJECT_NAME} "-framework Foundation" "-framework AVFoundation" "-framework CoreMedia" "-framework CoreVideo")
elseif(LINUX)
    target_include_directories(${PROJECT_NAME} PUBLIC)
    target_compile_definitions(${PROJECT_NAME} PUBLIC WEBRTC_LINUX WEBRTC_POSIX)
elseif(WIN32)
    target_compile_definitions(${PROJECT_NAME} PUBLIC WEBRTC_WIN NOMINMAX WIN32_LEAN_AND_MEAN NDEBUG)
    target_link_libraries(${PROJECT_NAME} user32 iphlpapi secur32 ws2_32 winmm)
endif()

if(EXISTS "${WEBRTC_LIB_PATH}" OR EXISTS "${WEBRTC_LIB_PATH_INSTALLED}")
    message(STATUS "WebRTC: Compiled version found '${TARGET_LINK_LIB}'")

    if(LINUX)
        sysroot_install()
    endif()

    return()
endif()

if(NOT EXISTS "${WEBRTC_SRC_DIR}/depot_tools")
    message(STATUS "WebRTC: fetch depot tools")
    file(MAKE_DIRECTORY ${WEBRTC_SRC_DIR})
    execute_command(
        COMMAND git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
        WORKING_DIRECTORY "${WEBRTC_SRC_DIR}"
    )
endif()

set(ENV{PATH} "${WEBRTC_SRC_DIR}/depot_tools${PATH_SEP}$ENV{PATH}")

file(MAKE_DIRECTORY ${WEBRTC_DIR})

message(STATUS "WebRTC: Configuring gclient for branch ${WEBRTC_BRANCH}")

execute_command(
    COMMAND gclient config --name src --unmanaged "https://webrtc.googlesource.com/src.git@${WEBRTC_BRANCH}"
    WORKING_DIRECTORY "${WEBRTC_DIR}"
)

if(APPLE)
    set(WEBRTC_TARGET_OS "['mac']")
elseif(WIN32)
    set(WEBRTC_TARGET_OS "['win']")
else()
    set(WEBRTC_TARGET_OS "['linux']")
endif()

file(APPEND "${WEBRTC_DIR}/.gclient" "target_os = ${WEBRTC_TARGET_OS}\n")

message(STATUS "WebRTC: Syncing Sources (No Hooks, Shallow)")
execute_command(
    COMMAND gclient sync -D --no-history --nohooks -j16
    WORKING_DIRECTORY "${WEBRTC_DIR}"
)

message(STATUS "WebRTC: Patching DEPS")
set(DEPS_FILE "${WEBRTC_SRC}/DEPS")
if(EXISTS "${DEPS_FILE}")
    file(READ "${DEPS_FILE}" DEPS_CONTENT)
    string(REPLACE 
        "'src/resources']," 
        "'src/resources'], 'condition': 'False'," 
        DEPS_CONTENT 
        "${DEPS_CONTENT}"
    )
    file(WRITE "${DEPS_FILE}" "${DEPS_CONTENT}")
else()
    message(WARNING "WebRTC: DEPS file not found. Optimization skipped.")
endif()

message(STATUS "WebRTC: Final Sync (Artifacts)")
execute_command(
    COMMAND gclient sync -D --no-history -j16
    WORKING_DIRECTORY "${WEBRTC_DIR}"
)

if(LINUX)
    sysroot_install()
endif()

file(GLOB PATCHES
    "${CMAKE_CURRENT_LIST_DIR}/patches/common/*.patch"
    "${CMAKE_CURRENT_LIST_DIR}/patches/${SOURCE_TARGET}/*.patch"
)

if (PATCHES)
    message(STATUS "WebRTC: patch")

    foreach(PATCH ${PATCHES})
        message(STATUS "Applying ${PATCH}")

        execute_process(
            COMMAND git apply --ignore-whitespace
            WORKING_DIRECTORY "${WEBRTC_SRC}"
            INPUT_FILE "${PATCH}"
            ERROR_VARIABLE PATCH_ERROR
            RESULT_VARIABLE RESULT)

        if (RESULT EQUAL 0)
            message(STATUS "Patch applied: ${PATCH}")
        else()
            # A retry after a failed build may already contain the patch.
            execute_process(
                COMMAND git apply --reverse --check --ignore-whitespace
                WORKING_DIRECTORY "${WEBRTC_SRC}"
                INPUT_FILE "${PATCH}"
                RESULT_VARIABLE REVERSE_RESULT
                ERROR_QUIET
            )
            if(NOT REVERSE_RESULT EQUAL 0)
                message(FATAL_ERROR "Could not apply ${PATCH}: ${PATCH_ERROR}")
            endif()
            message(STATUS "Patch already applied: ${PATCH}")
        endif()
    endforeach(PATCH)
endif()

if(WIN32 AND TARGET_CPU STREQUAL "arm64")
    # Backport LLVM 1ac17ec2bfdef467dfcd7aabd8c079c83cac4c13 to Clang 24's
    # generated header. The Windows SDK can include it inside extern "C++".
    set(ARM_HEADER "${WEBRTC_SRC}/third_party/llvm-build/Release+Asserts/lib/clang/24/include/arm_vector_types.h")
    file(READ "${ARM_HEADER}" ARM_TYPES)
    string(REGEX MATCH "__inline__ [^\n]* __arm_set_fpm_lscale[(][^\n]*\n[^\n]* __arm_set_fpm_nscale[(][^\n]*\n[^\n]* __arm_set_fpm_lscale2[(][^\n]*" HELPERS "${ARM_TYPES}")
    if(NOT HELPERS)
        message(FATAL_ERROR "Unexpected Clang ARM FPM declarations")
    endif()
    set(FIXED_HELPERS "#ifdef __cplusplus\nextern \"C\" {\n#endif\n${HELPERS}\n#ifdef __cplusplus\n}\n#endif")
    string(FIND "${ARM_TYPES}" "${FIXED_HELPERS}" ALREADY_FIXED)
    if(ALREADY_FIXED EQUAL -1)
        string(REPLACE "${HELPERS}" "${FIXED_HELPERS}" ARM_TYPES "${ARM_TYPES}")
        file(WRITE "${ARM_HEADER}" "${ARM_TYPES}")
    endif()
endif()

message(STATUS "WebRTC: generate")
set(COMPILE_ARGS "target_cpu=\"${TARGET_CPU}\" \
use_custom_libcxx=${CUSTOM_LIBCXX} \
is_clang=true \
is_debug=false \
is_component_build=false \
treat_warnings_as_errors=false \
rtc_include_opus=false \
rtc_opus_support_120ms_ptime=false \
rtc_opus_variable_complexity=false \
rtc_exclude_audio_processing_module=true \
rtc_build_tools=false \
rtc_build_examples=false \
rtc_use_x11=false \
rtc_use_x11_extensions=false \
rtc_use_pipewire=false \
rtc_link_pipewire=false \
rtc_use_h264=false \
rtc_include_builtin_audio_codecs=false \
rtc_enable_win_wgc=false \
rtc_build_libvpx=false \
rtc_build_opus=false \
rtc_libvpx_build_vp9=false \
rtc_include_pulse_audio=false \
rtc_include_internal_audio_device=false \
rtc_use_perfetto=false \
rtc_enable_protobuf=false \
rtc_include_tests=false \
rtc_include_dav1d_in_internal_decoder_factory=false \
rtc_enable_google_benchmarks=false \
use_rtti=true \
symbol_level=0 \
use_dbus=false \
use_udev=false \
proprietary_codecs=false \
enable_libaom=false \
enable_freetype=false \
libyuv_disable_jpeg=true \
libyuv_disable_rvv=true \
libyuv_include_tests=false")

if(WIN32)
    set(COMPILE_ARGS "${COMPILE_ARGS} win_enable_cfg_guards=true")
elseif(APPLE)
    set(COMPILE_ARGS "${COMPILE_ARGS} mac_deployment_target=\"${CMAKE_OSX_DEPLOYMENT_TARGET}\"")
elseif(LINUX)
    if(${TARGET_CPU} STREQUAL "arm")
        set(COMPILE_ARGS "${COMPILE_ARGS} custom_toolchain=\"//build/toolchain/linux:clang_arm\"")
    elseif(${TARGET_CPU} STREQUAL "arm64")
        set(COMPILE_ARGS "${COMPILE_ARGS} custom_toolchain=\"//build/toolchain/linux:clang_arm64\"")
    endif()
endif()

execute_command(
    COMMAND gn gen ${WEBRTC_BUILD} --args=${COMPILE_ARGS}
    WORKING_DIRECTORY "${WEBRTC_SRC}"
)

message(STATUS "WebRTC: compile")
if(APPLE)
    execute_command(
        COMMAND ninja -C "${WEBRTC_BUILD}" :default api/task_queue:default_task_queue_factory sdk:native_api pc:peer_connection
        WORKING_DIRECTORY "${WEBRTC_SRC}"
    )

    file(GLOB_RECURSE SDK_OBJC_FILES ${WEBRTC_SRC}/${WEBRTC_BUILD}/obj/*.o)

    execute_command(
        COMMAND ${CMAKE_AR} rc ${WEBRTC_SRC}/${WEBRTC_BUILD}/obj/libwebrtc.a ${SDK_OBJC_FILES}
    )
else()
    execute_command(
        COMMAND ninja -C "${WEBRTC_BUILD}"
        WORKING_DIRECTORY "${WEBRTC_SRC}"
    )
endif()

if(LINUX)
        # Ninja only schedules libc++/libc++abi for the target toolchain when
        # a linked output needs them; a static archive only cross build never
        # does, so the object globs below would come up empty and produce
        # hollow archives. Request the archives explicitly.
        execute_command(
            COMMAND ninja -C "${WEBRTC_BUILD}" obj/buildtools/third_party/libc++/libc++.a obj/buildtools/third_party/libc++abi/libc++abi.a
            WORKING_DIRECTORY "${WEBRTC_SRC}"
        )

        # Collect lib++ objects
        file(GLOB_RECURSE LibCPP_OBJS
            ${WEBRTC_SRC}/${WEBRTC_BUILD}/obj/buildtools/third_party/libc++/libc++/*.o
        )
        # Collect lib++abi objects
        file(GLOB_RECURSE LibCPP_ABI_OBJS
            ${WEBRTC_SRC}/${WEBRTC_BUILD}/obj/buildtools/third_party/libc++abi/libc++abi/*.o
        )
        # Create static libraries
        execute_command(
            COMMAND ${CMAKE_AR} rcs ${WEBRTC_SRC}/${WEBRTC_BUILD}/obj/libc++.a ${LibCPP_OBJS}
        )
        execute_command(
            COMMAND ${CMAKE_AR} rcs ${WEBRTC_SRC}/${WEBRTC_BUILD}/obj/libc++abi.a ${LibCPP_ABI_OBJS}
        )
        # Install libc++ and libc++abi headers and libraries
        install(
            FILES
                "${WEBRTC_SRC}/${WEBRTC_BUILD}/obj/libc++.a"
                "${WEBRTC_SRC}/${WEBRTC_BUILD}/obj/libc++abi.a"
            DESTINATION
                "${WEBRTC_INSTALL_DIR}/lib"
        )
        install(
            DIRECTORY "${WEBRTC_SRC}/third_party/libc++/src/include"
            DESTINATION "${WEBRTC_INSTALL_DIR}/include/third_party/libc++"
        )
        install(
            DIRECTORY "${WEBRTC_SRC}/buildtools/third_party/libc++/"
            DESTINATION "${WEBRTC_INSTALL_DIR}/include/third_party/libc++"
        )
        install(
            DIRECTORY "${WEBRTC_SRC}/third_party/libc++abi/src/include"
            DESTINATION "${WEBRTC_INSTALL_DIR}/include/third_party/libc++abi"
        )
endif()

install(FILES "${WEBRTC_LIB_PATH}" DESTINATION "${WEBRTC_INSTALL_DIR}/lib")
install(
    DIRECTORY "${WEBRTC_SRC}/"
    DESTINATION "${WEBRTC_INSTALL_DIR}/include"
    FILES_MATCHING
        PATTERN "*.h"
        PATTERN "*.inc"
        REGEX /src/base/ EXCLUDE
        REGEX /src/build/ EXCLUDE
        REGEX /src/build_overrides/ EXCLUDE
        REGEX /src/buildtools/ EXCLUDE
        REGEX /src/data/ EXCLUDE
        REGEX /src/docs/ EXCLUDE
        REGEX /src/examples/ EXCLUDE
        REGEX /src/out/ EXCLUDE
        REGEX /src/resources/ EXCLUDE
        REGEX /src/sdk/android/ EXCLUDE
        REGEX /src/stats/ EXCLUDE
        REGEX /src/style-guide/ EXCLUDE
        REGEX /src/test/ EXCLUDE
        REGEX /src/testing/ EXCLUDE
        REGEX "/src/third_party/(a[c-z].*|[b-k]|l[a-h|k-z].*|lib[a-x].*|[m-z])" EXCLUDE
        REGEX /src/tools/ EXCLUDE
        REGEX /src/tools_webrtc/ EXCLUDE
        REGEX /test/ EXCLUDE
)

# Delete empty directories
install(CODE "
    file(GLOB_RECURSE headers LIST_DIRECTORIES true ${WEBRTC_INSTALL_DIR}/include/!*)

    foreach(path \${headers})
        file(GLOB result \"\${path}/*\")
        list(LENGTH result file_count)

        if(file_count EQUAL 0)
            # DIR is empty
            file(REMOVE_RECURSE \${path})
        endif()
    endforeach()
")
