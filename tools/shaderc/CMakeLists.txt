cmake_minimum_required(VERSION 3.16)
project(shaderc C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_C_STANDARD 17)

# Root of the bgfx tree (this file lives at tools/shaderc/CMakeLists.txt)
get_filename_component(BGFX_ROOT "${CMAKE_CURRENT_SOURCE_DIR}/../../" ABSOLUTE)
get_filename_component(BX_ROOT   "${BGFX_ROOT}/../bx/"  ABSOLUTE)

# ---------------------------------------------------------------------------
# Common compile options (matching GENie release config, without -m64/-arch)
# ---------------------------------------------------------------------------
set(COMMON_CFLAGS
    -Wall -Wextra -ffast-math
    -Wno-unused-command-line-argument
    -Wfatal-errors -Wunused-value -Wundef
    -Wno-implicit-fallthrough
    -Wno-incompatible-pointer-types
    -Wno-parentheses-equality
    -Wno-undef
)
set(COMMON_CXXFLAGS ${COMMON_CFLAGS} -fno-rtti -fno-exceptions)

# Suppress "no symbols" archiver noise on macOS
if(APPLE)
    set(CMAKE_C_ARCHIVE_CREATE   "<CMAKE_AR> -rcs <TARGET> <LINK_FLAGS> <OBJECTS>")
    set(CMAKE_CXX_ARCHIVE_CREATE "<CMAKE_AR> -rcs <TARGET> <LINK_FLAGS> <OBJECTS>")
endif()

# ---------------------------------------------------------------------------
# Platform compat include (bx/include/compat/<platform>)
# ---------------------------------------------------------------------------
if(APPLE)
    set(BX_COMPAT_INCLUDE "${BX_ROOT}/include/compat/osx")
elseif(UNIX)
    set(BX_COMPAT_INCLUDE "${BX_ROOT}/include/compat/linux")
elseif(WIN32)
    set(BX_COMPAT_INCLUDE "${BX_ROOT}/include/compat/msvc")
endif()

# ===========================================================================
# fcpp
# ===========================================================================
add_library(fcpp STATIC
    ${BGFX_ROOT}/3rdparty/fcpp/cpp1.c
    ${BGFX_ROOT}/3rdparty/fcpp/cpp2.c
    ${BGFX_ROOT}/3rdparty/fcpp/cpp3.c
    ${BGFX_ROOT}/3rdparty/fcpp/cpp4.c
    ${BGFX_ROOT}/3rdparty/fcpp/cpp5.c
    ${BGFX_ROOT}/3rdparty/fcpp/cpp6.c
)
target_include_directories(fcpp PRIVATE ${BX_COMPAT_INCLUDE})
target_compile_definitions(fcpp PRIVATE
    __STDC_LIMIT_MACROS __STDC_FORMAT_MACROS __STDC_CONSTANT_MACROS
    NDEBUG
    NINCLUDE=64 NWORK=65536 NBUFF=65536 OLD_PREPROCESSOR=0
)
target_compile_options(fcpp PRIVATE ${COMMON_CFLAGS})

# ===========================================================================
# glslang
# ===========================================================================
add_library(glslang STATIC
    ${BGFX_ROOT}/3rdparty/glslang/SPIRV/CInterface/spirv_c_interface.cpp
    ${BGFX_ROOT}/3rdparty/glslang/SPIRV/GlslangToSpv.cpp
    ${BGFX_ROOT}/3rdparty/glslang/SPIRV/InReadableOrder.cpp
    ${BGFX_ROOT}/3rdparty/glslang/SPIRV/Logger.cpp
    ${BGFX_ROOT}/3rdparty/glslang/SPIRV/SpvBuilder.cpp
    ${BGFX_ROOT}/3rdparty/glslang/SPIRV/SpvPostProcess.cpp
    ${BGFX_ROOT}/3rdparty/glslang/SPIRV/SpvTools.cpp
    ${BGFX_ROOT}/3rdparty/glslang/SPIRV/disassemble.cpp
    ${BGFX_ROOT}/3rdparty/glslang/SPIRV/doc.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/CInterface/glslang_c_interface.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/GenericCodeGen/CodeGen.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/GenericCodeGen/Link.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/HLSL/hlslAttributes.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/HLSL/hlslGrammar.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/HLSL/hlslOpMap.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/HLSL/hlslParseHelper.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/HLSL/hlslParseables.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/HLSL/hlslScanContext.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/HLSL/hlslTokenStream.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/Constant.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/InfoSink.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/Initialize.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/IntermTraverse.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/Intermediate.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/ParseContextBase.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/ParseHelper.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/PoolAlloc.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/RemoveTree.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/Scan.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/ShaderLang.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/SpirvIntrinsics.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/SymbolTable.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/Versions.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/attribute.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/glslang_tab.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/intermOut.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/iomapper.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/limits.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/linkValidate.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/parseConst.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/preprocessor/Pp.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/preprocessor/PpAtom.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/preprocessor/PpContext.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/preprocessor/PpScanner.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/preprocessor/PpTokens.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/propagateNoContraction.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/MachineIndependent/reflection.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/OSDependent/Unix/ossource.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/ResourceLimits/ResourceLimits.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/ResourceLimits/resource_limits_c.cpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/stub.cpp
)
target_include_directories(glslang PRIVATE
    ${BX_COMPAT_INCLUDE}
    ${BGFX_ROOT}/3rdparty/glslang
    ${BGFX_ROOT}/3rdparty
    ${BGFX_ROOT}/3rdparty/spirv-tools/include
    ${BGFX_ROOT}/3rdparty/spirv-tools/source
)
target_compile_definitions(glslang PRIVATE
    __STDC_LIMIT_MACROS __STDC_FORMAT_MACROS __STDC_CONSTANT_MACROS
    NDEBUG
    ENABLE_OPT=1 ENABLE_HLSL=1
)
target_compile_options(glslang PRIVATE ${COMMON_CXXFLAGS})

# ===========================================================================
# glsl-optimizer
# ===========================================================================
add_library(glsl-optimizer STATIC
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ast_array_index.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ast_expr.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ast_function.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ast_to_hir.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ast_type.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/builtin_functions.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/builtin_types.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/builtin_variables.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/glcpp/glcpp-lex.c
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/glcpp/glcpp-parse.c
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/glcpp/pp.c
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/glsl_lexer.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/glsl_optimizer.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/glsl_parser.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/glsl_parser_extras.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/glsl_symbol_table.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/glsl_types.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/hir_field_selection.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_basic_block.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_builder.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_clone.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_constant_expression.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_equals.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_expression_flattening.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_function.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_function_can_inline.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_function_detect_recursion.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_hierarchical_visitor.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_hv_accept.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_import_prototypes.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_print_glsl_visitor.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_print_metal_visitor.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_print_visitor.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_rvalue_visitor.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_stats.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_unused_structs.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_validate.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/ir_variable_refcount.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/link_atomics.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/link_functions.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/link_interface_blocks.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/link_uniform_block_active_visitor.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/link_uniform_blocks.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/link_uniform_initializers.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/link_uniforms.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/link_varyings.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/linker.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/loop_analysis.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/loop_controls.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/loop_unroll.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_clip_distance.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_discard.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_discard_flow.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_if_to_cond_assign.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_instructions.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_jumps.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_mat_op_to_vec.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_named_interface_blocks.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_noise.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_offset_array.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_output_reads.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_packed_varyings.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_packing_builtins.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_ubo_reference.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_variable_index_to_cond_assign.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_vec_index_to_cond_assign.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_vec_index_to_swizzle.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_vector.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_vector_insert.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/lower_vertex_id.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_algebraic.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_array_splitting.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_constant_folding.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_constant_propagation.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_constant_variable.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_copy_propagation.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_copy_propagation_elements.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_cse.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_dead_builtin_variables.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_dead_builtin_varyings.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_dead_code.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_dead_code_local.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_dead_functions.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_flatten_nested_if_blocks.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_flip_matrices.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_function_inlining.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_if_simplification.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_minmax.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_noop_swizzle.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_rebalance_tree.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_redundant_jumps.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_structure_splitting.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_swizzle_swizzle.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_tree_grafting.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/opt_vectorize.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/s_expression.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/standalone_scaffolding.cpp
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl/strtod.c
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/mesa/main/imports.c
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/mesa/program/prog_hash_table.c
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/mesa/program/symbol_table.c
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/util/hash_table.c
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/util/ralloc.c
)
target_include_directories(glsl-optimizer PRIVATE
    ${BX_COMPAT_INCLUDE}
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/include
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/mesa
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/mapi
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl
)
target_compile_definitions(glsl-optimizer PRIVATE
    __STDC_LIMIT_MACROS __STDC_FORMAT_MACROS __STDC_CONSTANT_MACROS
    NDEBUG
)
target_compile_options(glsl-optimizer PRIVATE ${COMMON_CXXFLAGS})

# ===========================================================================
# spirv-opt  (spirv-tools: source, source/opt, source/reduce, source/val, source/util)
# ===========================================================================
add_library(spirv-opt STATIC
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/assembly_grammar.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/binary.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/diagnostic.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/disassemble.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/ext_inst.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/extensions.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/libspirv.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/name_mapper.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opcode.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/operand.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/aggressive_dead_code_elim_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/amd_ext_to_khr.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/analyze_live_input_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/basic_block.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/block_merge_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/block_merge_util.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/build_module.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/canonicalize_ids_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/ccp_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/cfg.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/cfg_cleanup_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/code_sink.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/combine_access_chains.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/compact_ids_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/composite.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/const_folding_rules.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/constants.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/control_dependence.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/convert_to_half_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/convert_to_sampled_image_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/copy_prop_arrays.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/dataflow.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/dead_branch_elim_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/dead_insert_elim_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/dead_variable_elimination.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/debug_info_manager.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/decoration_manager.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/def_use_manager.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/desc_sroa.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/desc_sroa_util.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/dominator_analysis.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/dominator_tree.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/eliminate_dead_constant_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/eliminate_dead_functions_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/eliminate_dead_functions_util.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/eliminate_dead_io_components_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/eliminate_dead_members_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/eliminate_dead_output_stores_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/feature_manager.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/fix_func_call_arguments.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/fix_storage_class.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/flatten_decoration_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/fold.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/fold_spec_constant_op_and_composite_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/folding_rules.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/freeze_spec_constant_value_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/function.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/graph.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/graphics_robust_access_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/if_conversion.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/inline_exhaustive_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/inline_opaque_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/inline_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/instruction.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/instruction_list.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/interface_var_sroa.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/interp_fixup_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/invocation_interlock_placement_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/ir_context.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/ir_loader.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/legalize_multidim_array_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/licm_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/liveness.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/local_access_chain_convert_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/local_redundancy_elimination.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/local_single_block_elim_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/local_single_store_elim_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/loop_dependence.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/loop_dependence_helpers.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/loop_descriptor.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/loop_fission.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/loop_fusion.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/loop_fusion_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/loop_peeling.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/loop_unroller.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/loop_unswitch_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/loop_utils.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/mem_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/merge_return_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/modify_maximal_reconvergence.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/module.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/opextinst_forward_ref_fixup_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/optimizer.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/pass_manager.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/pch_source_opt.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/private_to_local_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/propagator.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/reduce_load_size.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/redundancy_elimination.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/register_pressure.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/relax_float_ops_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/remove_dontinline_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/remove_duplicates_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/remove_unused_interface_variables_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/replace_desc_array_access_using_var_index.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/replace_invalid_opc.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/resolve_binding_conflicts_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/scalar_analysis.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/scalar_analysis_simplification.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/scalar_replacement_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/set_spec_constant_default_value_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/simplification_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/split_combined_image_sampler_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/spread_volatile_semantics.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/ssa_rewrite_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/strength_reduction_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/strip_debug_info_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/strip_nonsemantic_info_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/struct_cfg_analysis.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/struct_packing_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/switch_descriptorset_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/trim_capabilities_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/type_manager.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/types.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/unify_const_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/upgrade_memory_model.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/value_number_table.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/vector_dce.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/workaround1209.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/opt/wrap_opkill.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/parsed_operand.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/print.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/change_operand_reduction_opportunity.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/change_operand_to_undef_reduction_opportunity.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/conditional_branch_to_simple_conditional_branch_opportunity_finder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/conditional_branch_to_simple_conditional_branch_reduction_opportunity.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/merge_blocks_reduction_opportunity.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/merge_blocks_reduction_opportunity_finder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/operand_to_const_reduction_opportunity_finder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/operand_to_dominating_id_reduction_opportunity_finder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/operand_to_undef_reduction_opportunity_finder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/pch_source_reduce.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/reducer.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/reduction_opportunity.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/reduction_opportunity_finder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/reduction_pass.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/reduction_util.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/remove_block_reduction_opportunity.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/remove_block_reduction_opportunity_finder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/remove_function_reduction_opportunity.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/remove_function_reduction_opportunity_finder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/remove_instruction_reduction_opportunity.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/remove_selection_reduction_opportunity.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/remove_selection_reduction_opportunity_finder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/remove_struct_member_reduction_opportunity.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/remove_unused_instruction_reduction_opportunity_finder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/remove_unused_struct_member_reduction_opportunity_finder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/simple_conditional_branch_to_branch_opportunity_finder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/simple_conditional_branch_to_branch_reduction_opportunity.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/structured_construct_to_block_reduction_opportunity.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/structured_construct_to_block_reduction_opportunity_finder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/structured_loop_to_selection_reduction_opportunity.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/reduce/structured_loop_to_selection_reduction_opportunity_finder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/software_version.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/spirv_endian.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/spirv_optimizer_options.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/spirv_reducer_options.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/spirv_target_env.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/spirv_validator_options.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/table.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/table2.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/text.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/text_handler.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/to_string.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/util/bit_vector.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/util/parse_number.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/util/string_utils.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/basic_block.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/construct.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/function.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/instruction.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_adjacency.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_annotation.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_arithmetics.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_atomics.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_barriers.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_bitwise.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_builtins.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_capability.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_cfg.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_composites.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_constants.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_conversion.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_debug.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_decorations.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_derivatives.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_dot_product.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_execution_limitations.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_extensions.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_function.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_graph.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_group.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_id.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_image.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_instruction.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_interfaces.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_invalid_type.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_layout.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_literals.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_logical_pointers.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_logicals.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_memory.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_memory_semantics.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_mesh_shading.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_misc.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_mode_setting.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_non_uniform.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_pipe.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_primitives.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_ray_query.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_ray_tracing.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_ray_tracing_reorder.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_scopes.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_small_type_uses.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_tensor.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_tensor_layout.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validate_type.cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools/source/val/validation_state.cpp
)
target_include_directories(spirv-opt PRIVATE
    ${BX_COMPAT_INCLUDE}
    ${BGFX_ROOT}/3rdparty/spirv-tools
    ${BGFX_ROOT}/3rdparty/spirv-tools/include
    ${BGFX_ROOT}/3rdparty/spirv-tools/include/generated
    ${BGFX_ROOT}/3rdparty/spirv-tools/source
    ${BGFX_ROOT}/3rdparty/spirv-headers/include
)
target_compile_definitions(spirv-opt PRIVATE
    __STDC_LIMIT_MACROS __STDC_FORMAT_MACROS __STDC_CONSTANT_MACROS
    NDEBUG
)
target_compile_options(spirv-opt PRIVATE ${COMMON_CXXFLAGS})

# ===========================================================================
# spirv-cross
# ===========================================================================
add_library(spirv-cross STATIC
    ${BGFX_ROOT}/3rdparty/spirv-cross/spirv_cfg.cpp
    ${BGFX_ROOT}/3rdparty/spirv-cross/spirv_cpp.cpp
    ${BGFX_ROOT}/3rdparty/spirv-cross/spirv_cross.cpp
    ${BGFX_ROOT}/3rdparty/spirv-cross/spirv_cross_parsed_ir.cpp
    ${BGFX_ROOT}/3rdparty/spirv-cross/spirv_cross_util.cpp
    ${BGFX_ROOT}/3rdparty/spirv-cross/spirv_glsl.cpp
    ${BGFX_ROOT}/3rdparty/spirv-cross/spirv_hlsl.cpp
    ${BGFX_ROOT}/3rdparty/spirv-cross/spirv_msl.cpp
    ${BGFX_ROOT}/3rdparty/spirv-cross/spirv_parser.cpp
    ${BGFX_ROOT}/3rdparty/spirv-cross/spirv_reflect.cpp
)
target_include_directories(spirv-cross PRIVATE
    ${BX_COMPAT_INCLUDE}
    ${BGFX_ROOT}/3rdparty/spirv-cross/include
)
target_compile_definitions(spirv-cross PRIVATE
    __STDC_LIMIT_MACROS __STDC_FORMAT_MACROS __STDC_CONSTANT_MACROS
    NDEBUG
    SPIRV_CROSS_EXCEPTIONS_TO_ASSERTIONS
)
target_compile_options(spirv-cross PRIVATE ${COMMON_CXXFLAGS} -Wno-type-limits)

# ===========================================================================
# tint common definitions and includes
# ===========================================================================
if(APPLE)
    set(TINT_PLATFORM_DEFS
        TINT_BUILD_IS_MAC=1 TINT_BUILD_IS_LINUX=0 TINT_BUILD_IS_WIN=0)
elseif(WIN32)
    set(TINT_PLATFORM_DEFS
        TINT_BUILD_IS_MAC=0 TINT_BUILD_IS_LINUX=0 TINT_BUILD_IS_WIN=1)
else()
    set(TINT_PLATFORM_DEFS
        TINT_BUILD_IS_MAC=0 TINT_BUILD_IS_LINUX=1 TINT_BUILD_IS_WIN=0)
endif()

set(TINT_COMMON_DEFS
    __STDC_LIMIT_MACROS __STDC_FORMAT_MACROS __STDC_CONSTANT_MACROS
    NDEBUG
    TINT_BUILD_GLSL_WRITER=0
    TINT_BUILD_HLSL_WRITER=0
    TINT_BUILD_MSL_WRITER=0
    TINT_BUILD_NULL_WRITER=0
    TINT_BUILD_SPV_READER=1
    TINT_BUILD_SPV_WRITER=0
    TINT_BUILD_WGSL_READER=0
    TINT_BUILD_WGSL_WRITER=1
    TINT_ENABLE_IR_VALIDATION=0
    ${TINT_PLATFORM_DEFS}
)
set(TINT_COMMON_INCLUDES
    ${BX_COMPAT_INCLUDE}
    ${BGFX_ROOT}/3rdparty/dawn
    ${BGFX_ROOT}/3rdparty/dawn/src/tint
    ${BGFX_ROOT}/3rdparty/dawn/third_party/protobuf/src
    ${BGFX_ROOT}/3rdparty/dawn/third_party/abseil-cpp
    ${BGFX_ROOT}/3rdparty/spirv-tools
    ${BGFX_ROOT}/3rdparty/spirv-tools/include
    ${BGFX_ROOT}/3rdparty/spirv-tools/include/generated
    ${BGFX_ROOT}/3rdparty/spirv-headers/include
)

# ===========================================================================
# tint-api
# ===========================================================================
add_library(tint-api STATIC
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/api/common/vertex_pulling_config.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/api/helpers/generate_bindings.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/api/tint.cc
)
target_include_directories(tint-api PRIVATE ${TINT_COMMON_INCLUDES})
target_compile_definitions(tint-api PRIVATE ${TINT_COMMON_DEFS})
target_compile_options(tint-api PRIVATE ${COMMON_CXXFLAGS})

# ===========================================================================
# tint-lang  (spirv + wgsl lang layers)
# ===========================================================================
add_library(tint-lang STATIC
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/builtin_fn.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/intrinsic/data.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/ir/binary.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/ir/builtin_call.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/ir/copy_logical.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/ir/literal_operand.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/reader/common/common.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/reader/lower/atomics.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/reader/lower/builtins.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/reader/lower/decompose_strided_array.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/reader/lower/decompose_strided_matrix.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/reader/lower/lower.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/reader/lower/shader_io.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/reader/lower/texture.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/reader/lower/transpose_row_major.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/reader/lower/vector_element_pointer.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/reader/parser/parser.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/reader/reader.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/type/explicit_layout_array.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/type/image.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/type/sampled_image.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/validate/validate.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/analysis/relaxed_precision_decorations.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/common/binary_writer.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/common/function.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/common/instruction.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/common/module.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/common/operand.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/common/option_helper.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/common/output.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/printer/printer.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/raise/builtin_polyfill.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/raise/case_switch_to_if_else.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/raise/expand_implicit_splats.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/raise/fork_explicit_layout_types.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/raise/handle_matrix_arithmetic.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/raise/keep_binding_array_as_pointer.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/raise/merge_return.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/raise/pass_matrix_by_pointer.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/raise/raise.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/raise/remove_unreachable_in_loop_continuing.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/raise/resource_table_helper.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/raise/shader_io.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/raise/unary_polyfill.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/raise/var_for_dynamic_index.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/spirv/writer/writer.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/accessor_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/alias.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/assignment_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/binary_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/binding_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/blend_src_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/block_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/bool_literal_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/break_if_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/break_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/builder.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/builtin_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/call_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/call_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/case_selector.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/case_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/color_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/compound_assignment_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/const.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/const_assert.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/continue_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/diagnostic_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/diagnostic_control.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/diagnostic_directive.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/diagnostic_rule_name.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/discard_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/enable.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/extension.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/float_literal_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/for_loop_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/function.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/group_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/id_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/identifier.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/identifier_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/if_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/increment_decrement_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/index_accessor_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/input_attachment_index_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/int_literal_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/interpolate_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/invariant_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/let.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/literal_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/location_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/loop_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/member_accessor_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/module.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/must_use_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/node.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/override.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/parameter.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/phony_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/pipeline_stage.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/requires.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/return_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/stage_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/struct.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/struct_member.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/struct_member_align_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/struct_member_size_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/subgroup_size_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/switch_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/templated_identifier.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/type_decl.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/unary_op_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/var.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/variable.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/variable_decl_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/while_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ast/workgroup_attribute.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/enums.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/feature_status.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/inspector/entry_point.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/inspector/inspector.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/inspector/resource_binding.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/inspector/scalar.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/intrinsic/ctor_conv.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/intrinsic/data.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ir/atomic_vec2u_to_from_u64.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ir/builtin_call.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/ir/unary.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/program/program.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/program/program_builder.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/reserved_words.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/resolver/dependency_graph.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/resolver/incomplete_type.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/resolver/resolve.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/resolver/resolver.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/resolver/sem_helper.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/resolver/uniformity.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/resolver/unresolved_identifier.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/resolver/validator.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/accessor_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/array.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/array_count.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/behavior.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/block_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/break_if_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/builtin_enum_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/builtin_fn.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/call.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/call_target.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/for_loop_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/function.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/function_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/if_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/index_accessor_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/info.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/load.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/loop_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/materialize.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/member_accessor_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/module.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/node.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/struct.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/switch_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/type_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/value_constructor.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/value_conversion.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/value_expression.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/variable.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/sem/while_statement.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/writer/ast_printer/ast_printer.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/writer/common/common.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/writer/ir_to_program/ir_to_program.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/writer/output.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/writer/raise/ptr_to_ref.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/writer/raise/raise.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/writer/raise/value_to_let.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/wgsl/writer/writer.cc
)
target_include_directories(tint-lang PRIVATE ${TINT_COMMON_INCLUDES})
target_compile_definitions(tint-lang PRIVATE ${TINT_COMMON_DEFS})
target_compile_options(tint-lang PRIVATE ${COMMON_CXXFLAGS})

# ===========================================================================
# tint-core  (core lang layer + utils)
# ===========================================================================
add_library(tint-core STATIC
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/binary_op.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/constant/composite.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/constant/eval.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/constant/invalid.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/constant/manager.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/constant/node.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/constant/scalar.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/constant/splat.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/constant/string.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/constant/value.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/enums.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/intrinsic/ctor_conv.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/intrinsic/data.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/intrinsic/table.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/access.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/analysis/for_loop_analysis.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/analysis/integer_range_analysis.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/analysis/loop_analysis.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/analysis/subgroup_matrix.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/binary.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/bitcast.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/block.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/block_param.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/break_if.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/builder.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/builtin_call.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/call.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/clone_context.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/const_param_validator.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/constant.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/constexpr_if.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/construct.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/continue.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/control_instruction.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/convert.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/core_binary.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/core_builtin_call.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/core_unary.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/disassembler.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/discard.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/evaluator.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/exit.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/exit_if.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/exit_loop.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/exit_switch.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/function.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/function_param.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/if.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/instruction.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/instruction_result.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/let.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/load.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/load_vector_element.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/loop.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/member_builtin_call.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/module.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/multi_in_block.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/next_iteration.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/operand_instruction.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/override.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/phony.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/reflection.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/return.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/store.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/store_vector_element.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/switch.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/swizzle.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/terminate_invocation.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/terminator.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/array_length_from_immediate.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/array_length_from_uniform.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/bgra8unorm_polyfill.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/binary_polyfill.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/binding_remapper.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/block_decorated_structs.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/builtin_polyfill.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/builtin_scalarize.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/change_immediate_to_uniform.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/combine_access_instructions.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/conversion_polyfill.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/dead_code_elimination.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/decompose_access.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/demote_to_helper.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/direct_variable_access.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/multiplanar_external_texture.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/prepare_immediate_data.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/preserve_padding.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/prevent_infinite_loops.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/remove_continue_in_switch.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/remove_terminator_args.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/remove_uniform_vector_component_loads.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/rename_conflicts.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/resource_table.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/resource_table_helper.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/robustness.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/shader_io.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/signed_integer_polyfill.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/single_entry_point.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/std140.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/substitute_overrides.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/value_to_let.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/vectorize_scalar_matrix_constructors.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/vertex_pulling.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/transform/zero_init_workgroup_memory.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/type/array_count.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/unary.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/unreachable.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/unused.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/user_call.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/validator.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/value.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/ir/var.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/number.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/abstract_float.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/abstract_int.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/abstract_numeric.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/array.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/array_count.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/atomic.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/binding_array.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/bool.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/buffer.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/builtin_structs.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/depth_multisampled_texture.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/depth_texture.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/external_texture.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/f16.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/f32.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/function.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/i32.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/i8.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/input_attachment.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/invalid.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/manager.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/matrix.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/memory_view.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/multisampled_texture.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/node.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/numeric_scalar.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/pointer.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/reference.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/resource_table.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/resource_type.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/sampled_texture.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/sampler.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/sampler_kind.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/scalar.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/storage_texture.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/string.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/struct.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/subgroup_matrix.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/swizzle_view.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/texel_buffer.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/texture.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/texture_dimension.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/type.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/u16.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/u32.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/u64.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/u8.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/unique_node.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/vector.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/type/void.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/lang/core/unary_op.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/bytes/buffer_reader.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/bytes/reader.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/containers/containers.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/diagnostic/diagnostic.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/diagnostic/formatter.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/diagnostic/source.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/ice/debugger.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/ice/ice.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/macros/macros.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/math/math.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/memory/memory.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/reflection.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/result.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/rtti/castable.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/rtti/switch.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/strconv/float_to_string.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/symbol/generation_id.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/symbol/symbol.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/symbol/symbol_table.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/text/base64.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/text/color_mode.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/text/string.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/text/string_stream.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/text/styled_text.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/text/styled_text_printer.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/text/styled_text_printer_ansi.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/text/styled_text_theme.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/text/unicode.cc
    ${BGFX_ROOT}/3rdparty/dawn/src/tint/utils/text_generator/text_generator.cc
)
target_include_directories(tint-core PRIVATE ${TINT_COMMON_INCLUDES})
target_compile_definitions(tint-core PRIVATE ${TINT_COMMON_DEFS})
target_compile_options(tint-core PRIVATE ${COMMON_CXXFLAGS})

# ===========================================================================
# bx
# ===========================================================================
add_library(bx STATIC
    ${BX_ROOT}/src/allocator.cpp
    ${BX_ROOT}/src/bounds.cpp
    ${BX_ROOT}/src/bx.cpp
    ${BX_ROOT}/src/commandline.cpp
    ${BX_ROOT}/src/crtnone.cpp
    ${BX_ROOT}/src/debug.cpp
    ${BX_ROOT}/src/dtoa.cpp
    ${BX_ROOT}/src/easing.cpp
    ${BX_ROOT}/src/file.cpp
    ${BX_ROOT}/src/filepath.cpp
    ${BX_ROOT}/src/hash.cpp
    ${BX_ROOT}/src/math.cpp
    ${BX_ROOT}/src/mutex.cpp
    ${BX_ROOT}/src/os.cpp
    ${BX_ROOT}/src/process.cpp
    ${BX_ROOT}/src/semaphore.cpp
    ${BX_ROOT}/src/settings.cpp
    ${BX_ROOT}/src/sort.cpp
    ${BX_ROOT}/src/string.cpp
    ${BX_ROOT}/src/thread.cpp
    ${BX_ROOT}/src/timer.cpp
    ${BX_ROOT}/src/url.cpp
)
target_include_directories(bx PRIVATE
    ${BX_COMPAT_INCLUDE}
    ${BX_ROOT}/include
    ${BX_ROOT}/3rdparty
)
target_compile_definitions(bx PRIVATE
    __STDC_LIMIT_MACROS __STDC_FORMAT_MACROS __STDC_CONSTANT_MACROS
    NDEBUG
    BX_CONFIG_DEBUG=0
)
target_compile_options(bx PRIVATE ${COMMON_CXXFLAGS})

# ===========================================================================
# shaderc executable
# ===========================================================================
add_executable(shaderc
    ${BGFX_ROOT}/src/shader.cpp
    ${BGFX_ROOT}/src/shader_dxbc.cpp
    ${BGFX_ROOT}/src/shader_spirv.cpp
    ${BGFX_ROOT}/src/vertexlayout.cpp
    ${BGFX_ROOT}/tools/shaderc/shaderc.cpp
    ${BGFX_ROOT}/tools/shaderc/shaderc_dxil.cpp
    ${BGFX_ROOT}/tools/shaderc/shaderc_glsl.cpp
    ${BGFX_ROOT}/tools/shaderc/shaderc_hlsl.cpp
    ${BGFX_ROOT}/tools/shaderc/shaderc_metal.cpp
    ${BGFX_ROOT}/tools/shaderc/shaderc_pssl.cpp
    ${BGFX_ROOT}/tools/shaderc/shaderc_spirv.cpp
    ${BGFX_ROOT}/tools/shaderc/shaderc_wgsl.cpp
)
target_include_directories(shaderc PRIVATE
    ${BX_COMPAT_INCLUDE}
    ${BGFX_ROOT}/../bimg/include
    ${BGFX_ROOT}/include
    ${BGFX_ROOT}/3rdparty/directx-headers/include/directx
    ${BGFX_ROOT}/3rdparty/fcpp
    ${BGFX_ROOT}/3rdparty/glslang/glslang/Public
    ${BGFX_ROOT}/3rdparty/glslang/glslang/Include
    ${BGFX_ROOT}/3rdparty/glslang
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/include
    ${BGFX_ROOT}/3rdparty/glsl-optimizer/src/glsl
    ${BGFX_ROOT}/3rdparty/spirv-cross
    ${BGFX_ROOT}/3rdparty/spirv-tools/include
    ${BGFX_ROOT}/3rdparty/dawn
    ${BGFX_ROOT}/3rdparty/dawn/src
    ${BX_ROOT}/include
    ${BGFX_ROOT}/3rdparty/d3d4linux/include
    ${BGFX_ROOT}/3rdparty/directx-headers/include
    ${BGFX_ROOT}/3rdparty/directx-headers/include/wsl/stubs
)
target_compile_definitions(shaderc PRIVATE
    __STDC_LIMIT_MACROS __STDC_FORMAT_MACROS __STDC_CONSTANT_MACROS
    NDEBUG
    BX_CONFIG_DEBUG=0
)
target_compile_options(shaderc PRIVATE ${COMMON_CXXFLAGS})

target_link_libraries(shaderc PRIVATE
    fcpp
    glslang
    glsl-optimizer
    spirv-opt
    spirv-cross
    tint-api
    tint-lang
    tint-core
    bx
)

if(APPLE)
    target_link_libraries(shaderc PRIVATE "-framework Cocoa" pthread)
elseif(UNIX)
    target_link_libraries(shaderc PRIVATE pthread dl)
endif()
