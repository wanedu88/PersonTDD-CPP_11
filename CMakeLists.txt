cmake_minimum_required(VERSION 3.14)
project(PersonTDD-Cpp)

set(CMAKE_CXX_STANDARD 17)

# include(FetchContent)
# FetchContent_Declare(
#     googletest
#     URL https://github.com/google/googletest/archive/refs/tags/v1.16.0.zip
# )
# FetchContent_MakeAvailable(googletest)

add_subdirectory(googletest-1.16.0)

enable_testing()

add_executable(person_test test/person_test.cpp)


target_include_directories(person_test PRIVATE src)
target_link_libraries(person_test GTest::gtest_main)

if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(person_test PRIVATE --coverage)
    target_link_options(person_test PRIVATE --coverage)
endif()

include(GoogleTest)
gtest_discover_tests(person_test)
