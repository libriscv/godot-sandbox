# Add godot-cpp library
option(GODOTCPP_DISABLE_EXCEPTIONS "" OFF)
set(GODOTCPP_TARGET "template_release" CACHE STRING "")
add_subdirectory(godot-cpp)

# Add sandboxing library
option(RISCV_32I "" OFF)
option(RISCV_MEMORY_TRAPS "" OFF)
option(RISCV_EXT_V "" ON)
option(RISCV_DYNCALL_PC "" ON)

# libriscv's asmjit back-end is written against asmjit's universal compiler,
# which only has a code generator for x86-64 and AArch64. Everywhere else
# (x86-32, 32-bit ARM, ...) asmjit defines ASMJIT_NO_UJIT and the back-end
# compiles to nothing, so those hosts keep the C99 binary translator.
# Exclude a 32-bit build on a 64-bit processor (-m32), but treat an unknown
# pointer size as 64-bit: a CC/CXX-only MinGW cross leaves CMAKE_SIZEOF_VOID_P
# empty, see mingw_toolchain.cmake.
set(ASMJIT_HOST_SUPPORTED OFF)
if (CMAKE_SYSTEM_PROCESSOR MATCHES "^(x86_64|X86_64|AMD64|amd64|aarch64|arm64|ARM64)$"
	AND NOT CMAKE_SIZEOF_VOID_P EQUAL 4)
	set(ASMJIT_HOST_SUPPORTED ON)
endif()
option(RISCV_ASMJIT "" ${ASMJIT_HOST_SUPPORTED})

# The C99 translator and asmjit coexist: a cached AOT object claims decoder
# entries first and asmjit fills whatever remains. Desktop builds keep asmjit
# for immediate iteration and the C99 emitter/loader for baked shipping code.
option(RISCV_BINARY_TRANSLATION "" ON)
# Baking intentionally uses an external system compiler. Never embed TCC: its
# background compiler would suppress asmjit and would compile during play.
set(RISCV_LIBTCC OFF CACHE BOOL "" FORCE)

# libriscv's interpreter dispatch in assembly: NASM on x86-64 (ELF and MinGW),
# the C++ compiler on AArch64 (neither Windows nor Apple). Emscripten builds
# get the WebAssembly dispatch from libriscv on their own.
set(ASM_DISPATCH_HOST_SUPPORTED OFF)
if (NOT CMAKE_SIZEOF_VOID_P EQUAL 4 AND NOT MSVC AND NOT APPLE AND NOT EMSCRIPTEN)
	if (CMAKE_SYSTEM_PROCESSOR MATCHES "^(x86_64|X86_64|AMD64|amd64)$")
		find_program(NASM_EXECUTABLE nasm)
		if (NASM_EXECUTABLE)
			set(ASM_DISPATCH_HOST_SUPPORTED ON)
		else()
			message(WARNING "nasm not found: libriscv uses the C++ dispatch")
		endif()
	elseif (CMAKE_SYSTEM_PROCESSOR MATCHES "^(aarch64|arm64|ARM64)$"
		AND NOT WIN32 AND NOT MINGW_TOOLCHAIN)
		set(ASM_DISPATCH_HOST_SUPPORTED ON)
	endif()
endif()
option(RISCV_ASM_DISPATCH "" ${ASM_DISPATCH_HOST_SUPPORTED})
if (RISCV_ASM_DISPATCH)
	set(RISCV_EXPERIMENTAL ON CACHE BOOL "" FORCE)
endif()

add_subdirectory(libriscv/lib libriscv)
target_compile_definitions(riscv PUBLIC
	RISCV_SYSCALLS_MAX=600
	RISCV_BRK_MEMORY_SIZE=0x100000  # 1MB (we don't need much)
)
