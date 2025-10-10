cmake_minimum_required(VERSION 3.10)

# =========================================
# 🔹 Détection automatique du nom de l’émulateur
# =========================================
# Exemple : si tu lances cmake depuis build_emu1/, le nom de dossier "emu1"
# sera extrait automatiquement et utilisé comme nom du projet.

get_filename_component(BUILD_DIR_NAME ${CMAKE_BINARY_DIR} NAME)
string(REGEX REPLACE "build_" "" EMU_NAME ${BUILD_DIR_NAME})

if(NOT EXISTS "${CMAKE_SOURCE_DIR}/${EMU_NAME}_src")
    message(FATAL_ERROR "❌ Le dossier source '${EMU_NAME}_src' n’existe pas !")
endif()

message(STATUS "🧠 Configuration de l’émulateur : ${EMU_NAME}")

project(${EMU_NAME} LANGUAGES CXX)

# =========================================
# 🔹 Configuration standard C++
# =========================================
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if (MSVC)
    add_compile_options(/W4 /permissive-)
else()
    add_compile_options(-Wall -Wextra -pedantic)
endif()

# =========================================
# 🔹 Inclusion des fichiers sources
# =========================================
set(SRC_DIR "${CMAKE_SOURCE_DIR}/${EMU_NAME}_src")
include_directories(${SRC_DIR})

file(GLOB EMU_SOURCES "${SRC_DIR}/*.cpp")

# =========================================
# 🔹 SDL2 (si utilisée)
# =========================================
find_package(SDL2 REQUIRED)
include_directories(${SDL2_INCLUDE_DIRS})

# =========================================
# 🔹 Création de l’exécutable
# =========================================
add_executable(${EMU_NAME} ${EMU_SOURCES})
target_link_libraries(${EMU_NAME} ${SDL2_LIBRARIES})

message(STATUS "✅ ${EMU_NAME} prêt à être compilé !")
