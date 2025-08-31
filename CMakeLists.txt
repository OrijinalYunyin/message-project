cmake_minimum_required(VERSION 3.20)

project(ZmqMongoDbExampleProject VERSION 1.0 LANGUAGES CXX C)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(BUILD_TESTING OFF CACHE BOOL "Force disable testing for all subprojects" FORCE)
set(ENABLE_TESTS OFF CACHE BOOL "Force disable testing for all subprojects" FORCE)
set(ZMQ_BUILD_TESTS OFF CACHE BOOL "Force disable libzmq tests" FORCE)
set(CPPZMQ_BUILD_TESTS OFF CACHE BOOL "Force disable cppzmq tests" FORCE)

include(FetchContent)
find_package(Threads REQUIRED)

FetchContent_Declare(
      libzmq
      GIT_REPOSITORY https://github.com/zeromq/libzmq.git
      GIT_TAG        v4.3.5
)
FetchContent_Declare(
      cppzmq
      GIT_REPOSITORY https://github.com/zeromq/cppzmq.git
      GIT_TAG        v4.10.0
)
FetchContent_Declare(
    mongo-c-driver
    GIT_REPOSITORY https://github.com/mongodb/mongo-c-driver.git
    GIT_TAG        1.28.1 # C++ s�r�c�s� r3.11.0 ile uyumlu s�r�m
)
FetchContent_Declare(
    mongo-cxx-driver
    GIT_REPOSITORY https://github.com/mongodb/mongo-cxx-driver.git
    GIT_TAG        r3.11.0
    CMAKE_ARGS
        -DBUILD_SHARED_LIBS=ON
        -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}
)

FetchContent_MakeAvailable(libzmq)
FetchContent_MakeAvailable(cppzmq)
FetchContent_MakeAvailable(mongo-c-driver)
FetchContent_MakeAvailable(mongo-cxx-driver)

add_executable(server main.cpp)

target_link_libraries(server PRIVATE cppzmq mongocxx_shared Threads::Threads)


if(WIN32)
    add_custom_command(
          TARGET server POST_BUILD
          COMMAND ${CMAKE_COMMAND} -E copy_if_different
          $<TARGET_FILE:libzmq>
          $<TARGET_FILE_DIR:server>
    )

    add_custom_command(
          TARGET server POST_BUILD
          COMMAND ${CMAKE_COMMAND} -E copy_if_different
          $<TARGET_FILE:mongocxx_shared> # "mongocxx" -> "mongocxx_shared"
          $<TARGET_FILE_DIR:server>
    )
    add_custom_command(
          TARGET server POST_BUILD
          COMMAND ${CMAKE_COMMAND} -E copy_if_different
          $<TARGET_FILE:bsoncxx_shared> # "bsoncxx" -> "bsoncxx_shared"
          $<TARGET_FILE_DIR:server>
    )
    add_custom_command(
          TARGET server POST_BUILD
          COMMAND ${CMAKE_COMMAND} -E copy_if_different
          $<TARGET_FILE:mongoc_shared> # "mongoc-1.0" -> "mongoc_shared"
          $<TARGET_FILE_DIR:server>
    )
    add_custom_command(
          TARGET server POST_BUILD
          COMMAND ${CMAKE_COMMAND} -E copy_if_different
          $<TARGET_FILE:bson_shared> # "bson-1.0" -> "bson_shared"
          $<TARGET_FILE_DIR:server>
    )
endif()