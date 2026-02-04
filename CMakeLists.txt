# CMakeList.txt : CMake project for renderotc, include source and define
# project specific logic here.
#
cmake_minimum_required (VERSION 3.28)

# Enable Hot Reload for MSVC compilers if supported.
if (POLICY CMP0141)
  cmake_policy(SET CMP0141 NEW)
  set(CMAKE_MSVC_DEBUG_INFORMATION_FORMAT "$<IF:$<AND:$<C_COMPILER_ID:MSVC>,$<CXX_COMPILER_ID:MSVC>>,$<$<CONFIG:Debug,RelWithDebInfo>:EditAndContinue>,$<$<CONFIG:Debug,RelWithDebInfo>:ProgramDatabase>>")
endif()

set(CMAKE_TOOLCHAIN_FILE ${CMAKE_CURRENT_SOURCE_DIR}/vcpkg/scripts/buildsystems/vcpkg.cmake CACHE STRING "Vcpkg toolchain file")

# Allow overriding include/lib dirs from the CLI or GUI
set(PROJECT_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/includes" CACHE PATH "Project include directory")
set(PROJECT_SRC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/src" CACHE PATH "Project source code directory")

project (renderotc LANGUAGES C CXX)

file(GLOB_RECURSE SOURCES "src/*.cpp")

# Add source to this project's executable.
add_executable(renderotc ${SOURCES})

set_target_properties(renderotc PROPERTIES
    WIN32_EXECUTABLE $<NOT:$<CONFIG:Debug>>
)

find_package(Vulkan REQUIRED)
find_package(VulkanHeaders CONFIG)
find_package(VulkanMemoryAllocator CONFIG REQUIRED)
find_package(VulkanUtilityLibraries CONFIG REQUIRED)
find_package(fastgltf REQUIRED)
find_package(fmt CONFIG REQUIRED)
find_package(SDL2 CONFIG REQUIRED)
find_package(imgui CONFIG REQUIRED)
find_package(glm CONFIG REQUIRED)
find_package(Stb REQUIRED)
find_package(vk-bootstrap CONFIG REQUIRED)

target_link_libraries(renderotc PRIVATE Vulkan::Vulkan)
target_link_libraries(renderotc PRIVATE Vulkan::Headers GPUOpen::VulkanMemoryAllocator)
target_link_libraries(renderotc PRIVATE Vulkan::SafeStruct Vulkan::LayerSettings Vulkan::UtilityHeaders Vulkan::CompilerConfiguration)
target_link_libraries(renderotc
    PRIVATE
    $<TARGET_NAME_IF_EXISTS:SDL2::SDL2main>
    $<IF:$<TARGET_EXISTS:SDL2::SDL2>,SDL2::SDL2,SDL2::SDL2-static>
)
target_link_libraries(renderotc PRIVATE fastgltf::fastgltf)
target_link_libraries(renderotc PRIVATE fmt::fmt)
target_link_libraries(renderotc PRIVATE imgui::imgui)
target_link_libraries(renderotc PRIVATE glm::glm)
target_link_libraries(renderotc PRIVATE vk-bootstrap::vk-bootstrap vk-bootstrap::vk-bootstrap-compiler-warnings)


target_include_directories(renderotc PRIVATE ${Stb_INCLUDE_DIR})

# Add include folder to the target's include path
target_include_directories(renderotc PRIVATE "${PROJECT_INCLUDE_DIR}")

find_program(GLSL_VALIDATOR glslangValidator HINTS /usr/bin /usr/local/bin $ENV{VULKAN_SDK}/Bin/ $ENV{VULKAN_SDK}/Bin32/)
    
if (CMAKE_VERSION VERSION_GREATER 3.12)
  set_property(TARGET renderotc PROPERTY CXX_STANDARD 20)
endif()

# TODO: Add tests and install targets if needed.
