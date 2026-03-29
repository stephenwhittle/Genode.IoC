cmake_minimum_required(VERSION 3.14)
project(Genode.IoC LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# PROJECT_IS_TOP_LEVEL is available from cmake 3.21
if (CMAKE_VERSION VERSION_LESS 3.21)
  if ("${CMAKE_PROJECT_NAME}" STREQUAL "Genode.IoC")
    set(PROJECT_IS_TOP_LEVEL ON)
  endif()
endif ()

option(GNIOC_BUILD_TESTS "Build tests" ${PROJECT_IS_TOP_LEVEL})
option(GNIOC_BUILD_BENCHMARKS "Build benchmark executable" ${PROJECT_IS_TOP_LEVEL})

add_library(Genode.IoC INTERFACE)
target_include_directories(Genode.IoC INTERFACE include)

if (GNIOC_BUILD_TESTS)
    enable_testing()

    add_executable(tests tests/Unit.cpp)
    target_link_libraries(tests PRIVATE Genode.IoC)

    set(TEST_NAMES
        TestDefaultConstruction
        TestAutoWiring
        TestInterfaceBinding
        TestInterfaceDependency
        TestBuilderFactory
        TestSingletonScope
        TestLocalScope
        TestPointerReturnsNullptr
        TestOutOfOrderRegistration
        TestCapture
        TestCaptureFromScope
        TestRequireAutoRegistersInCurrentContext
        TestInstantiate
        TestRequireThrowsOnUnresolvable
        TestInstantiateThrowsOnUnresolvable
        TestDestructionOrder
        TestDestructionOrderMultipleChains
        TestDestructionOrderComplex
        TestDestructionOrderSingleton
        TestComplexDependencyTree
    )

    foreach(name IN LISTS TEST_NAMES)
        add_test(NAME ${name} COMMAND tests ${name})
    endforeach()

endif()

if (GNIOC_BUILD_BENCHMARKS)
    add_executable(benchmarks tests/Benchmark.cpp)
    target_link_libraries(benchmarks PRIVATE Genode.IoC)
endif()
