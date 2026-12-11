# Script to build Qt6.
#
# Copyright (c) 2015-2026 by Gilles Caulier <caulier dot gilles at gmail dot com>
#
# Redistribution and use is allowed according to the terms of the BSD license.
# For details see the accompanying COPYING-CMAKE-SCRIPTS file.
#

set(EXTPREFIX_qt ${EXTPREFIX})

message(STATUS "Build Qt6 with OpenSSL from the system: ${ENABLE_SYSTEM_OPENSSL}")
message(STATUS "Build Qt6 for the architecture        : ${CMAKE_SYSTEM_PROCESSOR}")

if(CMAKE_SYSTEM_PROCESSOR MATCHES "aarch64")

    set(QT_URL  https://download.qt.io/official_releases/qt/6.11/6.11.3/single/qt-everywhere-src-6.11.3.tar.xz)
    set(QT_HASH f5bc717bd4ec3e5058391a96f6418c98)

else() # Intel

    set(QT_URL  https://download.qt.io/official_releases/qt/6.11/6.11.3/single/qt-everywhere-src-6.11.3.tar.xz)
    set(QT_HASH f5bc717bd4ec3e5058391a96f6418c98)

#    set(QT_URL https://download.qt.io/official_releases/qt/6.12/6.12.0/single/qt-everywhere-src-6.12.0.tar.xz)
#    set(QT_HASH ac677cc64158740f257fd37a5b4c5ffb)

endif()

message(STATUS "Downloading Qt6 archive               : ${QT_URL}")

configure_file(${CMAKE_CURRENT_SOURCE_DIR}/qt6_cmake_path.patch.cmake.in
               ${CMAKE_CURRENT_BINARY_DIR}/qt6_cmake_path.patch)

# Linux with G++ compiler

include("config-qt6-linux.cmake")

if(ENABLE_SYSTEM_OPENSSL)

    ExternalProject_Add(ext_qt6
        DOWNLOAD_DIR ${EXTERNALS_DOWNLOAD_DIR}

        URL ${QT_URL}
        URL_MD5 ${QT_HASH}

        PATCH_COMMAND ${PATCH_COMMAND} -p1 -i ${CMAKE_CURRENT_SOURCE_DIR}/qt611-fix-compile.patch

        CONFIGURE_COMMAND <SOURCE_DIR>/configure ${QT_CONFIG}

        # Compile with Ninja build framework.
        BUILD_COMMAND ninja

        INSTALL_COMMAND ninja install

        UPDATE_COMMAND ""
        BUILD_IN_SOURCE 1
        ALWAYS 0
    )

else()

    ExternalProject_Add(ext_qt6
        DOWNLOAD_DIR ${EXTERNALS_DOWNLOAD_DIR}

        URL ${QT_URL}
        URL_MD5 ${QT_HASH}

        PATCH_COMMAND ${PATCH_COMMAND} -p1 -i ${CMAKE_CURRENT_SOURCE_DIR}/qt6-openssl-linked.patch &&
                      ${PATCH_COMMAND} -p1 -i ${CMAKE_CURRENT_SOURCE_DIR}/qt611-fix-compile.patch

        CMAKE_ARGS -DOPENSSL_LIBS='-l${EXTPREFIX}/local/lib/libssl.a -l${EXTPREFIX}/local/lib/libcrypto.a -lpthread -ldl'
                   -DOPENSSL_INCDIR='${EXTPREFIX}/local/include/openssl/'
                   -DOPENSSL_LIBDIR='${EXTPREFIX}/local/lib'

        CONFIGURE_COMMAND <SOURCE_DIR>/configure ${QT_CONFIG}

        # Compile with Ninja build framework.
        BUILD_COMMAND ninja

        INSTALL_COMMAND ninja install

        UPDATE_COMMAND ""
        BUILD_IN_SOURCE 1
        ALWAYS 0
    )

endif()
