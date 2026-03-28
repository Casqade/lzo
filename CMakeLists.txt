cmake_minimum_required(VERSION 3.15 FATAL_ERROR)

set(TARGET lzo)
project(${TARGET} VERSION 1.07 LANGUAGES C ASM_MASM)


add_library(${TARGET} STATIC)
target_sources(${TARGET}
PRIVATE
  src/alloc.c
  src/io.c
  src/lzo_crc.c
  src/lzo_dll.c
  src/lzo_init.c
  src/lzo_ptr.c
  src/lzo_str.c
  src/lzo_util.c
  src/lzo1.c
  src/lzo1_99.c
  src/lzo1a.c
  src/lzo1a_99.c
  src/lzo1b_1.c
  src/lzo1b_2.c
  src/lzo1b_3.c
  src/lzo1b_4.c
  src/lzo1b_5.c
  src/lzo1b_6.c
  src/lzo1b_7.c
  src/lzo1b_8.c
  src/lzo1b_9.c
  src/lzo1b_9x.c
  src/lzo1b_99.c
  src/lzo1b_cc.c
  src/lzo1b_d1.c
  src/lzo1b_d2.c
  src/lzo1b_rr.c
  src/lzo1b_xx.c
  src/lzo1c_1.c
  src/lzo1c_2.c
  src/lzo1c_3.c
  src/lzo1c_4.c
  src/lzo1c_5.c
  src/lzo1c_6.c
  src/lzo1c_7.c
  src/lzo1c_8.c
  src/lzo1c_9.c
  src/lzo1c_9x.c
  src/lzo1c_99.c
  src/lzo1c_cc.c
  src/lzo1c_d1.c
  src/lzo1c_d2.c
  src/lzo1c_rr.c
  src/lzo1c_xx.c
  src/lzo1f_1.c
  src/lzo1f_9x.c
  src/lzo1f_d1.c
  src/lzo1f_d2.c
  src/lzo1x_1.c
  src/lzo1x_1k.c
  src/lzo1x_1l.c
  src/lzo1x_1o.c
  src/lzo1x_9x.c
  src/lzo1x_d1.c
  src/lzo1x_d2.c
  src/lzo1x_d3.c
  src/lzo1x_o.c
  src/lzo1y_1.c
  src/lzo1y_9x.c
  src/lzo1y_d1.c
  src/lzo1y_d2.c
  src/lzo1y_d3.c
  src/lzo1y_o.c
  src/lzo1z_9x.c
  src/lzo1z_d1.c
  src/lzo1z_d2.c
  src/lzo1z_d3.c
  src/lzo2a_9x.c
  src/lzo2a_d1.c
  src/lzo2a_d2.c

  src/lzo_mchw.ch
  src/lzo_swd.ch
  src/lzo1_cm.ch
  src/lzo1_d.ch
  src/lzo1a_cm.ch
  src/lzo1a_cr.ch
  src/lzo1b_c.ch
  src/lzo1b_cm.ch
  src/lzo1b_cr.ch
  src/lzo1b_d.ch
  src/lzo1b_r.ch
  src/lzo1b_sm.ch
  src/lzo1b_tm.ch
  src/lzo1f_d.ch
  src/lzo1x_c.ch
  src/lzo1x_d.ch
  src/lzo1x_oo.ch
  src/lzo2a_d.ch

  src/i386/d_asm2/lzo1x_f1.asm
  src/i386/d_asm2/lzo1x_f2.asm
  src/i386/d_asm2/lzo1x_s1.asm
  src/i386/d_asm2/lzo1x_s2.asm
  src/i386/d_asm2/lzo1y_f1.asm
  src/i386/d_asm2/lzo1y_f2.asm
  src/i386/d_asm2/lzo1y_s1.asm
  src/i386/d_asm2/lzo1y_s2.asm
  src/i386/d_asm2/lzo1c_s1.asm
  src/i386/d_asm2/lzo1c_s2.asm
  src/i386/d_asm2/lzo1f_f1.asm
  src/i386/d_asm2/lzo1f_f2.asm
)


set_target_properties( ${TARGET} PROPERTIES
  C_STANDARD_REQUIRED ON
  C_STANDARD 99
)


target_compile_definitions( ${TARGET} PUBLIC
  _HAS_EXCEPTIONS=0
)


if(${BUILD_SHARED_LIBS})
  if(CMAKE_CXX_COMPILER_ID STREQUAL "MSVC")
    set_target_properties(${TARGET} PROPERTIES
      MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>DLL"
    )
  endif()

else()
  if(CMAKE_CXX_COMPILER_ID STREQUAL "MSVC")
    set_target_properties(${TARGET} PROPERTIES
      MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>"
    )
  else()
    target_link_libraries(${TARGET} PUBLIC
      -static
      -static-libgcc
      -static-libstdc++
    )
  endif()

endif()


include(GNUInstallDirs)
target_include_directories(${TARGET} PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_LIST_DIR}/${CMAKE_INSTALL_INCLUDEDIR}>
)
