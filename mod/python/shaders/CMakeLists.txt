# SPDX-License-Identifier: Apache-2.0
# Copyright Contributors to the Moonray Project

# if building at the same time as scene_rdl2 we need to get access to the
# scene_rdl2 python module before it is installed so point to it in the
# build directory. Otherwie it should already be in the environment
if (EXISTS "${CMAKE_BINARY_DIR}/moonray/scene_rdl2" AND IS_DIRECTORY "${CMAKE_BINARY_DIR}/moonray/scene_rdl2")
    set(SCENE_RDL2_PYTHON_DIR ${CMAKE_BINARY_DIR}/moonray/scene_rdl2/mod/python/py_scene_rdl2)
elseif(EXISTS "${CMAKE_BINARY_DIR}/openmoonray/moonray/scene_rdl2" AND IS_DIRECTORY "${CMAKE_BINARY_DIR}/openmoonray/moonray/scene_rdl2")
    set(SCENE_RDL2_PYTHON_DIR ${CMAKE_BINARY_DIR}/openmoonray/moonray/scene_rdl2/mod/python/py_scene_rdl2)
endif()

# path_list_prepend joins with the platform's path separator; the generator runs on the configured
# Python, as its shebang line does not work everywhere. On Windows the build's DLLs are in bin/.
set(_generator_env --modify RDL2_DSO_PATH=path_list_prepend:${CMAKE_BINARY_DIR}/rdl2dso)
if (SCENE_RDL2_PYTHON_DIR)
    list(APPEND _generator_env --modify PYTHONPATH=path_list_prepend:${SCENE_RDL2_PYTHON_DIR})
endif()
if (WIN32)
    list(APPEND _generator_env --modify PATH=path_list_prepend:${CMAKE_BINARY_DIR}/bin)
endif()

add_custom_command(
    OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/shaders.py
    COMMAND ${CMAKE_COMMAND} -E env ${_generator_env} ${Python_EXECUTABLE} ${GENERATE_PYTHON_CREATE_FUNCTIONS} -o ${CMAKE_CURRENT_BINARY_DIR}/shaders.py
    COMMENT "Generating shaders.py"
    DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/../generate_python_create_functions/generate_python_create_functions"
)

add_custom_target(
	shaders ALL
	DEPENDS ${CMAKE_CURRENT_BINARY_DIR}/shaders.py
)

add_dependencies(shaders all_shader_dsos)
if (SCENE_RDL2_PYTHON_DIR)
    # the generator imports the scene_rdl2 Python module from the build directory
    add_dependencies(shaders __scene_rdl2__ scene_rdl2_module)
endif()

# The generator loads every DSO in <build>/rdl2dso: run it once all of them are built, so shaders.py is
# complete and no DSO is replaced while it is loaded (Windows cannot overwrite a loaded file).
function(_shaders_depend_on_all_dsos)
    get_property(_dsos GLOBAL PROPERTY MOONRAY_RDL2DSO_TARGETS)
    if (_dsos)
        add_dependencies(shaders ${_dsos})
    endif()
endfunction()
cmake_language(DEFER DIRECTORY ${CMAKE_SOURCE_DIR} CALL _shaders_depend_on_all_dsos)

if (EXISTS "${CMAKE_BINARY_DIR}/moonray/scene_rdl2" AND IS_DIRECTORY "${CMAKE_BINARY_DIR}/moonray/scene_rdl2")
	add_dependencies(shaders scene_rdl2)
	add_dependencies(shaders DwaEmissiveMaterial CheckerboardMap TestInputsMap TestBoolOutputMap TestColorOutputMap TestDisplacement2Map TestInputsMap TestIntOutputMap TestMat3fOutputMap TestMat4fOutputMap TestNormalMap2Map TestRgbaOutputMap TestVec4fOutputMap TestInputsDisplacement TestInputsNormalMap )
elseif(EXISTS "${CMAKE_BINARY_DIR}/openmoonray/moonray/scene_rdl2" AND IS_DIRECTORY "${CMAKE_BINARY_DIR}/openmoonray/moonray/scene_rdl2")
	add_dependencies(shaders scene_rdl2)
	add_dependencies(shaders DwaEmissiveMaterial CheckerboardMap TestInputsMap TestBoolOutputMap TestColorOutputMap TestDisplacement2Map TestInputsMap TestIntOutputMap TestMat3fOutputMap TestMat4fOutputMap TestNormalMap2Map TestRgbaOutputMap TestVec4fOutputMap TestInputsDisplacement TestInputsNormalMap )
endif()

set(python_install_dir
		python/lib/python${Python_VERSION_MAJOR}.${Python_VERSION_MINOR}/${PACKAGE_NAME})

install(FILES ${CMAKE_CURRENT_BINARY_DIR}/shaders.py DESTINATION ${python_install_dir})
