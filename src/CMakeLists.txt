find_package(CURL REQUIRED)
find_package(OpenSSL REQUIRED)
find_package(aio REQUIRED)
find_package(RapidJSON REQUIRED MODULE)

if(BUILD_STATIC_TOOLS)
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(CURL_PC REQUIRED libcurl)
    set(STATIC_TOOL_LINK_LIBRARIES ${CURL_PC_STATIC_LDFLAGS})
endif()

link_libraries(rt pthread resolv)

add_subdirectory(overlaybd)

add_library(overlaybd_image_lib
  image_file.cpp
  image_service.cpp
  switch_file.cpp
  bk_download.cpp
  prefetch.cpp
  tools/sha256file.cpp
  tools/comm_func.cpp
  api_server.cpp
)
target_include_directories(overlaybd_image_lib PUBLIC
  ${CURL_INCLUDE_DIRS}
  ${OPENSSL_INCLUDE_DIR}
  ${RAPIDJSON_INCLUDE_DIRS}
  ${PHOTON_INCLUDE_DIR}
)

target_link_libraries(overlaybd_image_lib
  photon_static
  overlaybd_lib
  ${CURL_LIBRARIES}
  ${OPENSSL_SSL_LIBRARY}
  ${OPENSSL_CRYPTO_LIBRARY}
  ${AIO_LIBRARIES}
)

# Propagate resize .o files to all consumers of overlaybd_image_lib.
# These provide the resize_fs() symbol needed by photon's resize_extfs().
if (NOT ORIGIN_EXT2FS)
    set_property(SOURCE image_file.cpp APPEND PROPERTY COMPILE_DEFINITIONS PHOTON_ENABLE_RESIZE)
    target_link_libraries(overlaybd_image_lib
        ${E2FS_RESIZE_DIR}/resize2fs.o
        ${E2FS_RESIZE_DIR}/extent.o
        ${E2FS_RESIZE_DIR}/resource_track.o
        ${E2FS_LIBRARIES}
    )
    add_dependencies(overlaybd_image_lib libext2fs_build)
endif()

if(BUILD_TCMU)
  add_executable(overlaybd-tcmu
    main.cpp
  )
  target_include_directories(overlaybd-tcmu PUBLIC
    ${TCMU_INCLUDE_DIR}
    ${CURL_INCLUDE_DIRS}
    ${OPENSSL_INCLUDE_DIR}
    ${RAPIDJSON_INCLUDE_DIRS}
    ${PHOTON_INCLUDE_DIR}
  )
  target_link_libraries(overlaybd-tcmu
    photon_static
    overlaybd_lib
    overlaybd_image_lib
    tcmu_static
    ${CURL_LIBRARIES}
    ${OPENSSL_SSL_LIBRARY}
    ${OPENSSL_CRYPTO_LIBRARY}
    ${AIO_LIBRARIES}
  )

  install(TARGETS overlaybd-tcmu DESTINATION /opt/overlaybd/bin)
  install(FILES example_config/overlaybd-tcmu.service DESTINATION /opt/overlaybd/)
endif()
install(FILES example_config/overlaybd.json DESTINATION /etc/overlaybd/)
install(FILES example_config/cred.json DESTINATION /opt/overlaybd/)
if (NOT ORIGIN_EXT2FS AND NOT BUILD_STATIC_TOOLS)
    install(DIRECTORY ${LIBEXT2FS_INSTALL_DIR}/lib DESTINATION /opt/overlaybd/ USE_SOURCE_PERMISSIONS)
endif()

add_subdirectory(tools)
if (BUILD_TESTING)
    add_subdirectory(test)
endif ()
