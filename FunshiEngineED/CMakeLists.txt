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
# El editor consume el motor como libreria pura (sin fuentes/ejecutable editor).
set(FUNSHI_BUILD_EDITOR OFF CACHE BOOL "Core: sin fuentes de editor" FORCE)
set(BUILD_RUNTIME OFF CACHE BOOL "Core: no modo runtime-only" FORCE)
add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/../third_party/FunshiEngineCore/FunshiEngineC
                 ${CMAKE_BINARY_DIR}/funshi_core)

# --- Editor (fuentes propiedad del editor) -----------------------------------
# F3-B (en progreso): las fuentes editor siguen fisicamente en el arbol de Core
# (submodulo) para conservar includes relativos; se compilan AQUI como
# ejecutable del editor enlazando funshi_engine (Core-only). Cuando se muevan
# fisicamente a este repo, cambiar CORE_SRC_DIR -> SRC_DIR y ajustar includes.
set(CORE_SRC_DIR ${CMAKE_CURRENT_SOURCE_DIR}/../third_party/FunshiEngineCore/FunshiEngineC/src)
set(LOCAL_SRC_DIR ${CMAKE_CURRENT_SOURCE_DIR}/src)

file(GLOB_RECURSE _ED_GUI       CONFIGURE_DEPENDS ${CORE_SRC_DIR}/GUI/*.cpp)
file(GLOB_RECURSE _ED_GUIMGR    CONFIGURE_DEPENDS ${CORE_SRC_DIR}/GUIManager/*.cpp)
file(GLOB_RECURSE _ED_PROY      CONFIGURE_DEPENDS ${CORE_SRC_DIR}/Proyectos/*.cpp)
file(GLOB_RECURSE _ED_EXPORT    CONFIGURE_DEPENDS ${CORE_SRC_DIR}/Exportador/*.cpp)
file(GLOB_RECURSE _ED_INSP      CONFIGURE_DEPENDS ${CORE_SRC_DIR}/Inspeccion/*.cpp)
file(GLOB_RECURSE _ED_STATES    CONFIGURE_DEPENDS ${CORE_SRC_DIR}/States/*.cpp)

set(EDITOR_SOURCES
    ${_ED_GUI} ${_ED_GUIMGR} ${_ED_PROY} ${_ED_EXPORT} ${_ED_INSP} ${_ED_STATES}
    ${CORE_SRC_DIR}/Configuracion/EditorConfig.cpp
    ${CORE_SRC_DIR}/Events/EditorEventBus.cpp
    ${CORE_SRC_DIR}/Input/EditorInput.cpp
    ${CORE_SRC_DIR}/FileManager/PortapapelesSistema.cpp
    ${CORE_SRC_DIR}/FileManager/ReceptorDropGlfw.cpp
    ${CORE_SRC_DIR}/Herramientas/IconosGUI/CatalogoIconos.cpp
    ${CORE_SRC_DIR}/Herramientas/IconosGUI/IconosGUI.cpp
    ${CORE_SRC_DIR}/Herramientas/IconosGUI/ReglaIconoCatalogo.cpp
    ${CORE_SRC_DIR}/Scenes/GizmoController.cpp
    ${CORE_SRC_DIR}/main.cpp
)

# ImGuizmo vive fuera de src/.
file(GLOB IMGUIZMO_SOURCES CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/ImGuizmo/*.cpp)
file(GLOB IMGUIZMO_HEADERS CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/ImGuizmo/*.h)

# Backend ImGui OpenGL3 (del snapshot editor) para renderizar la UI del editor.
# Nota: pertenece a la variante grafica; se mantiene aqui como puente.
set(EDITOR_IMGUI_BACKEND)
if(EXISTS ${LOCAL_SRC_DIR}/ImGui/imgui_impl_opengl3.cpp)
    list(APPEND EDITOR_IMGUI_BACKEND ${LOCAL_SRC_DIR}/ImGui/imgui_impl_opengl3.cpp)
endif()

add_executable(FunshiEngineEditor
    ${EDITOR_SOURCES}
    ${IMGUIZMO_SOURCES}
    ${IMGUIZMO_HEADERS}
    ${EDITOR_IMGUI_BACKEND})

target_link_libraries(FunshiEngineEditor PRIVATE funshi_engine)
target_include_directories(FunshiEngineEditor PRIVATE
    ${CORE_SRC_DIR}
    ${LOCAL_SRC_DIR}
    ${LOCAL_SRC_DIR}/ImGui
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

message(STATUS "Editor: compila fuentes editor enlazando funshi_engine (Core-only, FUNSHI_BUILD_EDITOR=OFF)")
