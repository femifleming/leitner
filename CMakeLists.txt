cmake_minimum_required(VERSION 3.22)

# macOS: one universal build for Apple silicon and Intel
set(CMAKE_OSX_ARCHITECTURES "arm64;x86_64" CACHE STRING "Universal binary")
set(CMAKE_OSX_DEPLOYMENT_TARGET "11.0" CACHE STRING "Minimum macOS")

project(Leitner VERSION 0.6.0 LANGUAGES C CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

option(LEITNER_BUILD_TESTS "Build the offline tests" OFF)
option(LEITNER_COPY_AFTER_BUILD "Install the plug-ins into your user plug-in folders after building" ON)

# JUCE: the submodule in this folder
set(JUCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/JUCE")
if(NOT EXISTS "${JUCE_DIR}/CMakeLists.txt" AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../JUCE/CMakeLists.txt")
    set(JUCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../JUCE")
endif()
if(NOT EXISTS "${JUCE_DIR}/CMakeLists.txt")
    message(FATAL_ERROR "JUCE is missing: run  git submodule update --init")
endif()
add_subdirectory("${JUCE_DIR}" "${CMAKE_BINARY_DIR}/JUCE")

if(APPLE)
    set(LT_FORMATS AU VST3 Standalone)
elseif(WIN32)
    set(LT_FORMATS VST3 Standalone)
else()
    set(LT_FORMATS VST3 LV2 Standalone)
endif()

juce_add_plugin(Leitner
    VERSION 0.6.0
    COMPANY_NAME "Leitner"
    COMPANY_WEBSITE "https://github.com/femifleming/Leitner"
    BUNDLE_ID "com.leitner.leitner"
    PLUGIN_MANUFACTURER_CODE Frkp
    PLUGIN_CODE Ltnr
    FORMATS ${LT_FORMATS}
    PRODUCT_NAME "Leitner"
    DESCRIPTION "Spatialization after Bernhard Leitner and Iannis Xenakis: an Ambisonics encoder, 3rd to 7th order"
    ICON_BIG "${CMAKE_CURRENT_SOURCE_DIR}/Resources/icon_1024.png"
    LV2URI "https://github.com/femifleming/Cloudfin/Leitner"
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE
    AU_MAIN_TYPE kAudioUnitType_Effect
    VST3_CATEGORIES Fx Spatial
    COPY_PLUGIN_AFTER_BUILD ${LEITNER_COPY_AFTER_BUILD})

# CLAP (all three systems), through clap-juce-extensions: see cmake/Clap.cmake
include(cmake/Clap.cmake)
clap_add(Leitner "com.leitner.leitner" audio-effect ambisonic)

# the faltung faces: lowercase Inter and IBM Plex Mono (SIL Open Font License, Resources/fonts)
juce_add_binary_data(LeitnerData HEADER_NAME LeitnerData.h NAMESPACE LeitnerData SOURCES
    Resources/fonts/Inter-Regular.ttf Resources/fonts/Inter-Medium.ttf
    Resources/fonts/IBMPlexMono-Regular.ttf Resources/fonts/IBMPlexMono-Medium.ttf)
set_target_properties(LeitnerData PROPERTIES POSITION_INDEPENDENT_CODE ON)

set(LT_SOURCES Source/LeitnerProcessor.cpp Source/LeitnerEditor.cpp Source/Ui.cpp)
set(LT_DEFS JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0 JUCE_VST3_CAN_REPLACE_VST2=0 JUCE_DISPLAY_SPLASH_SCREEN=0)
set(LT_INCLUDES "${CMAKE_CURRENT_SOURCE_DIR}/Source" "${CMAKE_CURRENT_SOURCE_DIR}/Source/dsp")

target_sources(Leitner PRIVATE ${LT_SOURCES})
target_compile_definitions(Leitner PUBLIC ${LT_DEFS})
target_include_directories(Leitner PRIVATE ${LT_INCLUDES})
target_link_libraries(Leitner
    PRIVATE
        LeitnerData
        juce::juce_audio_utils
        juce::juce_dsp
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags)

#==============================================================================
# tests (not part of the plug-in): cmake -B build -DLEITNER_BUILD_TESTS=ON
#==============================================================================
if(LEITNER_BUILD_TESTS)
    juce_add_console_app(LeitnerTest PRODUCT_NAME "LeitnerTest")
    target_sources(LeitnerTest PRIVATE tests/OfflineTest.cpp ${LT_SOURCES})
    target_compile_definitions(LeitnerTest PRIVATE ${LT_DEFS} JUCE_MODAL_LOOPS_PERMITTED=1)
    target_include_directories(LeitnerTest PRIVATE ${LT_INCLUDES})
    target_link_libraries(LeitnerTest PRIVATE LeitnerData juce::juce_audio_utils juce::juce_dsp juce::juce_audio_formats PUBLIC juce::juce_recommended_config_flags)
endif()
