cmake_minimum_required(VERSION 3.15)

set(FUNSHI_VERSION "0.5.6" CACHE STRING "Versión del producto (X.Y.Z)")
project(FunshiEngineEditor VERSION ${FUNSHI_VERSION} LANGUAGES C CXX)
message(STATUS "FunshiEngineEditor ${PROJECT_VERSION} (FUNSHI_VERSION=${FUNSHI_VERSION})")

set(FUNSHI_APP_ICON "app.ico")
string(REPLACE "." "," FUNSHI_VERSION_COMMA "${FUNSHI_VERSION}")
set(FUNSHI_VERSION_COMMA "${FUNSHI_VERSION_COMMA},0")

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
if(MSVC)
    add_compile_options(/utf-8)
endif()
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>DLL")

# --- Core (submodulo) --------------------------------------------------------
# El editor consume el motor como biblioteca: el nucleo aporta todo el codigo
# compartido y las fabricas de backend; esta aplicacion solo aporta el punto de
# entrada y la implementacion ImGui de la API grafica elegida.
set(FUNSHI_BUILD_EDITOR OFF CACHE BOOL "Core: sin ejecutable propio" FORCE)
set(BUILD_RUNTIME OFF CACHE BOOL "Core: no modo runtime-only" FORCE)

# Ubicacion del nucleo. Por defecto es el submodulo; se puede override para
# validar contra un arbol de Core en desarrollo.
set(FUNSHI_CORE_SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../third_party/FunshiEngineCore/FunshiEngineC"
    CACHE PATH "Raiz de FunshiEngineC (nucleo)")

add_subdirectory(${FUNSHI_CORE_SOURCE_DIR} ${CMAKE_BINARY_DIR}/funshi_core)

# --- Editor (punto de composicion) -------------------------------------------
set(LOCAL_SRC_DIR ${CMAKE_CURRENT_SOURCE_DIR}/src)

# El backend ImGui concreto (OpenGL3) vive en la variante, nunca en el nucleo.
set(_EDITOR_IMGUI_BACKEND ${LOCAL_SRC_DIR}/ImGui/imgui_impl_opengl3.cpp)
set(_EDITOR_IMGUI_BACKEND_SOURCES)
if(EXISTS ${_EDITOR_IMGUI_BACKEND})
    list(APPEND _EDITOR_IMGUI_BACKEND_SOURCES ${_EDITOR_IMGUI_BACKEND})
endif()

add_executable(FunshiEngineEditor
    ${LOCAL_SRC_DIR}/main.cpp
    ${_EDITOR_IMGUI_BACKEND_SOURCES})

target_link_libraries(FunshiEngineEditor PRIVATE funshi_engine)
target_include_directories(FunshiEngineEditor PRIVATE
    ${FUNSHI_CORE_SOURCE_DIR}/src
    ${LOCAL_SRC_DIR}
    ${LOCAL_SRC_DIR}/ImGui
    ${CMAKE_CURRENT_SOURCE_DIR}/External
    ${CMAKE_CURRENT_SOURCE_DIR}/ImGuizmo)

set_target_properties(FunshiEngineEditor PROPERTIES OUTPUT_NAME "FunshiEngineGL")

if(WIN32)
    target_link_libraries(FunshiEngineEditor PRIVATE shell32)
    if(EXISTS ${CMAKE_CURRENT_SOURCE_DIR}/packaging/icon/app.rc.in)
        configure_file(
            ${CMAKE_CURRENT_SOURCE_DIR}/packaging/icon/app.rc.in
            ${CMAKE_BINARY_DIR}/FunshiEngineGL.rc @ONLY)
        if(EXISTS ${CMAKE_CURRENT_SOURCE_DIR}/packaging/icon/app.ico)
            file(COPY ${CMAKE_CURRENT_SOURCE_DIR}/packaging/icon/app.ico
                 DESTINATION ${CMAKE_BINARY_DIR})
        endif()
        target_sources(FunshiEngineEditor PRIVATE ${CMAKE_BINARY_DIR}/FunshiEngineGL.rc)
    endif()
endif()
set_target_properties(FunshiEngineEditor PROPERTIES WIN32_EXECUTABLE TRUE)

message(STATUS "Editor: punto de entrada sobre funshi_engine (Core + API inyectada)")
