#
# QuickJS Javascript Engine
# CMake 构建系统（2026-03-05，从 Makefile 转换）
#
# Copyright (c) 2017-2021 Fabrice Bellard
# Copyright (c) 2017-2021 Charlie Gordon
#

cmake_minimum_required(VERSION 3.10)
project(quickjs C)

# 读取版本号
file(READ "${CMAKE_CURRENT_SOURCE_DIR}/VERSION" QUICKJS_VERSION)
string(STRIP "${QUICKJS_VERSION}" QUICKJS_VERSION)

# ============================================================
# 构建选项
# ============================================================
option(CONFIG_LTO     "启用链接时优化（LTO）"     OFF)
option(CONFIG_WERROR  "将警告视为错误"             OFF)
option(CONFIG_M32     "强制32位构建（仅 x86_64）" OFF)
option(CONFIG_ASAN    "启用地址消毒剂"             OFF)
option(CONFIG_MSAN    "启用内存消毒剂"             OFF)
option(CONFIG_UBSAN   "启用未定义行为消毒剂"       OFF)
option(CONFIG_PROFILE "启用 gprof 性能分析"        OFF)
option(BUILD_EXAMPLES "构建示例程序"               ON)

# ============================================================
# 平台检测
# ============================================================
if(CMAKE_SYSTEM_NAME STREQUAL "Darwin")
    set(CONFIG_DARWIN ON)
elseif(CMAKE_SYSTEM_NAME STREQUAL "FreeBSD")
    set(CONFIG_FREEBSD ON)
    # FreeBSD 不支持 LTO
    set(CONFIG_LTO OFF CACHE BOOL "" FORCE)
endif()

# 仅 Linux 支持共享库示例
if(NOT WIN32 AND NOT CONFIG_DARWIN AND NOT CONFIG_FREEBSD)
    set(CONFIG_SHARED_LIBS ON)
else()
    set(CONFIG_SHARED_LIBS OFF)
endif()

# ============================================================
# 编译标志
# ============================================================
set(QJS_CFLAGS -g -Wall -fwrapv)

if(CMAKE_C_COMPILER_ID MATCHES "Clang")
    list(APPEND QJS_CFLAGS
        -Wextra
        -Wno-sign-compare
        -Wno-missing-field-initializers
        -Wundef -Wuninitialized
        -Wunused -Wno-unused-parameter
        -Wwrite-strings
        -Wchar-subscripts -funsigned-char
    )
elseif(CMAKE_C_COMPILER_ID STREQUAL "GNU")
    list(APPEND QJS_CFLAGS
        -Wno-array-bounds
        -Wno-format-truncation
        -Wno-infinite-recursion
    )
endif()

if(CONFIG_WERROR)
    list(APPEND QJS_CFLAGS -Werror)
endif()

if(CONFIG_M32)
    list(APPEND QJS_CFLAGS -msse2 -mfpmath=sse)
    if(NOT WIN32)
        list(APPEND QJS_CFLAGS -m32)
    endif()
endif()

# 消毒剂和性能分析标志（编译+链接都需要）
set(QJS_SANITIZER_FLAGS)
if(CONFIG_ASAN)
    list(APPEND QJS_SANITIZER_FLAGS -fsanitize=address -fno-omit-frame-pointer)
endif()
if(CONFIG_MSAN)
    list(APPEND QJS_SANITIZER_FLAGS -fsanitize=memory -fno-omit-frame-pointer)
endif()
if(CONFIG_UBSAN)
    list(APPEND QJS_SANITIZER_FLAGS -fsanitize=undefined -fno-omit-frame-pointer)
endif()
if(CONFIG_PROFILE)
    list(APPEND QJS_SANITIZER_FLAGS -p)
endif()

list(APPEND QJS_CFLAGS ${QJS_SANITIZER_FLAGS})

# ============================================================
# 编译定义
# ============================================================
set(QJS_DEFINES
    _GNU_SOURCE
    "CONFIG_VERSION=\"${QUICKJS_VERSION}\""
)
if(WIN32)
    list(APPEND QJS_DEFINES __USE_MINGW_ANSI_STDIO)
endif()

# 检测 closefrom（glibc 2.34+）
if(NOT WIN32)
    include(CheckSymbolExists)
    check_symbol_exists(closefrom "unistd.h" HAVE_CLOSEFROM)
    if(HAVE_CLOSEFROM)
        list(APPEND QJS_DEFINES HAVE_CLOSEFROM)
    endif()
endif()

# ============================================================
# 链接库
# ============================================================
set(QJS_LINK_LIBS m pthread)
if(NOT WIN32)
    list(APPEND QJS_LINK_LIBS dl)
endif()

# ============================================================
# LTO 配置
# ============================================================
if(CONFIG_LTO)
    include(CheckIPOSupported)
    check_ipo_supported(RESULT IPO_SUPPORTED OUTPUT IPO_OUTPUT)
    if(IPO_SUPPORTED)
        set(CMAKE_INTERPROCEDURAL_OPTIMIZATION TRUE)
    else()
        message(WARNING "LTO 不受支持: ${IPO_OUTPUT}")
    endif()
endif()

# ============================================================
# 辅助函数：统一配置目标编译/链接属性
# ============================================================
function(qjs_configure_target target)
    target_compile_options(${target} PRIVATE ${QJS_CFLAGS} -O2)
    target_compile_definitions(${target} PRIVATE ${QJS_DEFINES})
    if(QJS_SANITIZER_FLAGS)
        target_link_options(${target} PRIVATE ${QJS_SANITIZER_FLAGS})
    endif()
    if(CONFIG_M32 AND NOT WIN32)
        target_link_options(${target} PRIVATE -m32)
    endif()
endfunction()

# ============================================================
# quickjs 核心库源文件
# ============================================================
set(QJS_LIB_SOURCES
    quickjs.c
    dtoa.c
    libregexp.c
    libunicode.c
    cutils.c
    quickjs-libc.c
)

# ============================================================
# libquickjs 静态库
# ============================================================
add_library(libquickjs STATIC ${QJS_LIB_SOURCES})
set_target_properties(libquickjs PROPERTIES OUTPUT_NAME quickjs)
qjs_configure_target(libquickjs)
target_include_directories(libquickjs PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")

# ============================================================
# qjsc：JS 编译器（不依赖 repl.c，优先构建）
# ============================================================
add_executable(qjsc qjsc.c)
target_compile_options(qjsc PRIVATE ${QJS_CFLAGS} -O2)
target_compile_definitions(qjsc PRIVATE
    ${QJS_DEFINES}
    "CONFIG_CC=\"${CMAKE_C_COMPILER}\""
    "CONFIG_PREFIX=\"${CMAKE_INSTALL_PREFIX}\""
)
if(QJS_SANITIZER_FLAGS)
    target_link_options(qjsc PRIVATE ${QJS_SANITIZER_FLAGS})
endif()
target_link_libraries(qjsc PRIVATE libquickjs ${QJS_LINK_LIBS})

# ============================================================
# 生成 repl.c（由 qjsc 从 repl.js 生成）
# ============================================================
set(REPL_C "${CMAKE_CURRENT_BINARY_DIR}/repl.c")
add_custom_command(
    OUTPUT "${REPL_C}"
    COMMAND qjsc -s -c -o "${REPL_C}" -m "${CMAKE_CURRENT_SOURCE_DIR}/repl.js"
    DEPENDS qjsc "${CMAKE_CURRENT_SOURCE_DIR}/repl.js"
    COMMENT "从 repl.js 生成 repl.c"
)

# ============================================================
# qjs：JS 解释器
# ============================================================
add_executable(qjs qjs.c "${REPL_C}")
qjs_configure_target(qjs)
if(NOT WIN32)
    target_link_options(qjs PRIVATE -rdynamic)
endif()
target_link_libraries(qjs PRIVATE libquickjs ${QJS_LINK_LIBS})

# ============================================================
# run-test262：TC39 测试套件运行器
# ============================================================
add_executable(run-test262 run-test262.c)
qjs_configure_target(run-test262)
target_link_libraries(run-test262 PRIVATE libquickjs ${QJS_LINK_LIBS})

# ============================================================
# 示例程序（非交叉编译时才构建）
# ============================================================
if(BUILD_EXAMPLES AND NOT CMAKE_CROSSCOMPILING
        AND NOT CONFIG_ASAN AND NOT CONFIG_MSAN AND NOT CONFIG_UBSAN)

    # examples/hello：静态 JS 编译示例
    set(HELLO_C "${CMAKE_CURRENT_BINARY_DIR}/hello.c")
    add_custom_command(
        OUTPUT "${HELLO_C}"
        COMMAND qjsc -e
            -fno-string-normalize -fno-map -fno-promise -fno-typedarray
            -fno-regexp -fno-json -fno-eval -fno-proxy
            -fno-date -fno-module-loader
            -o "${HELLO_C}"
            "${CMAKE_CURRENT_SOURCE_DIR}/examples/hello.js"
        DEPENDS qjsc "${CMAKE_CURRENT_SOURCE_DIR}/examples/hello.js"
        COMMENT "从 examples/hello.js 生成 hello.c"
    )
    add_executable(hello "${HELLO_C}")
    qjs_configure_target(hello)
    target_link_libraries(hello PRIVATE libquickjs ${QJS_LINK_LIBS})
    set_target_properties(hello PROPERTIES
        RUNTIME_OUTPUT_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/examples"
    )

    # examples/test_fib：外部 C 模块静态编译示例
    set(TEST_FIB_C "${CMAKE_CURRENT_BINARY_DIR}/test_fib.c")
    add_custom_command(
        OUTPUT "${TEST_FIB_C}"
        COMMAND qjsc -e
            -M "${CMAKE_CURRENT_SOURCE_DIR}/examples/fib.so,fib"
            -m -o "${TEST_FIB_C}"
            "${CMAKE_CURRENT_SOURCE_DIR}/examples/test_fib.js"
        DEPENDS qjsc "${CMAKE_CURRENT_SOURCE_DIR}/examples/test_fib.js"
        COMMENT "从 examples/test_fib.js 生成 test_fib.c"
    )
    add_executable(test_fib "${TEST_FIB_C}" examples/fib.c)
    qjs_configure_target(test_fib)
    target_link_libraries(test_fib PRIVATE libquickjs ${QJS_LINK_LIBS})
    set_target_properties(test_fib PROPERTIES
        RUNTIME_OUTPUT_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/examples"
    )

endif() # BUILD_EXAMPLES

# ============================================================
# 共享库（仅 Linux）
# ============================================================
if(CONFIG_SHARED_LIBS)

    # examples/fib.so
    add_library(fib SHARED examples/fib.c)
    set_target_properties(fib PROPERTIES
        PREFIX ""
        OUTPUT_NAME fib
        LIBRARY_OUTPUT_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/examples"
    )
    target_compile_options(fib PRIVATE ${QJS_CFLAGS} -O2 -fPIC)
    target_compile_definitions(fib PRIVATE ${QJS_DEFINES} JS_SHARED_LIBRARY)
    target_include_directories(fib PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")

    # examples/point.so
    add_library(point SHARED examples/point.c)
    set_target_properties(point PROPERTIES
        PREFIX ""
        OUTPUT_NAME point
        LIBRARY_OUTPUT_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/examples"
    )
    target_compile_options(point PRIVATE ${QJS_CFLAGS} -O2 -fPIC)
    target_compile_definitions(point PRIVATE ${QJS_DEFINES} JS_SHARED_LIBRARY)
    target_include_directories(point PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")

    # tests/bjson.so
    add_library(bjson SHARED tests/bjson.c)
    set_target_properties(bjson PROPERTIES
        PREFIX ""
        OUTPUT_NAME bjson
        LIBRARY_OUTPUT_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/tests"
    )
    target_compile_options(bjson PRIVATE ${QJS_CFLAGS} -O2 -fPIC)
    target_compile_definitions(bjson PRIVATE ${QJS_DEFINES} JS_SHARED_LIBRARY)
    target_link_libraries(bjson PRIVATE ${QJS_LINK_LIBS})
    target_include_directories(bjson PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")

endif() # CONFIG_SHARED_LIBS

# ============================================================
# 安装规则
# ============================================================
install(TARGETS qjs qjsc
    RUNTIME DESTINATION bin
)
install(TARGETS libquickjs
    ARCHIVE DESTINATION lib/quickjs
)
install(FILES quickjs.h quickjs-libc.h
    DESTINATION include/quickjs
)
