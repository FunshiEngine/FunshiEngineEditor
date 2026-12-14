cmake_minimum_required(VERSION 3.15)

# Versión del producto, fuente ÚNICA: alimenta la de project() y el recurso
# VERSIONINFO del .exe de Windows (packaging/icon/app.rc.in).
set(FUNSHI_VERSION "0.5.6" CACHE STRING "Versión del producto (X.Y.Z)")
project(FunshiEngineEditor VERSION ${FUNSHI_VERSION} LANGUAGES C CXX)
message(STATUS "FunshiEngineEditor ${PROJECT_VERSION} (FUNSHI_VERSION=${FUNSHI_VERSION})")

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# --- Core (submodulo) --------------------------------------------------------
# F3-A (integracion minima): el repo Editor consume Core como submodulo.
# Por ahora el ejecutable/editor se construye desde las fuentes del Core
# (FUNSHI_BUILD_EDITOR=ON), lo que garantiza que Editor y Core compilan juntos
# con la misma version pineada. La extraccion fisica de fuentes editor desde
# Core hacia este repo (F3-B) se hara en bloques posteriores.
#
# El arbol src/ local es el snapshot heredado (7434295) y queda como referencia
# durante la migracion; NO se compila en este paso para evitar duplicar simbolos
# con funshi_engine.
set(FUNSHI_BUILD_EDITOR ON CACHE BOOL "Core: compilar fuentes de editor" FORCE)
set(BUILD_RUNTIME OFF CACHE BOOL "Core: no modo runtime-only" FORCE)

add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/../third_party/FunshiEngineCore/FunshiEngineC
                 ${CMAKE_BINARY_DIR}/funshi_core)

# Alias de conveniencia para construir el editor desde este repo.
add_custom_target(FunshiEngineEditor ALL DEPENDS FunshiEngineC)

message(STATUS "Editor repo: consume Core submodule (build delegada a funshi_engine/FunshiEngineC)")
