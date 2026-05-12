cmake_minimum_required(VERSION 3.22)
project(test-package)

if (NOT CMAKE_CXX_STANDARD)
    set(CMAKE_CXX_STANDARD 26)
endif ()

if (CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    add_compile_options(-Wall -Wextra -Wpedantic)
endif ()

#include(external/sdl.cmake) # <---- uncomment this here to break the compilation database import

include(../cmake/CPM.cmake)

# find dependencies
CPMAddPackage("gh:Neargye/magic_enum#v0.9.7")

add_executable(${PROJECT_NAME}
        src/main.cpp
)

target_link_libraries(${PROJECT_NAME} PUBLIC
        magic_enum::magic_enum
        #SDL3::SDL3
)

target_compile_features(${PROJECT_NAME} PUBLIC cxx_std_23)

install(
        TARGETS ${PROJECT_NAME}
        EXPORT export_${PROJECT_NAME}
        ARCHIVE DESTINATION lib
        LIBRARY DESTINATION lib
        RUNTIME DESTINATION bin
        INCLUDES DESTINATION include
)
