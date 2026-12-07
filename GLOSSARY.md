# LARP

LARP runs an Xbox title on a PC: it loads the title, emulates its system calls, and translates its graphics work to D3D12 or Vulkan.

## Memory

**Host memory**:
RAM that the `larp.exe` process itself owns, apart from the title: caches, translation output, pipeline work, and bookkeeping.
_Avoid_: RAM, process memory, system memory

**Title memory**:
Memory that the emulated title reserves and commits through the emulated system calls.
_Avoid_: Guest memory, game memory, xmem

**GPU memory**:
Memory on the graphics adapter that LARP allocates for the title's resources: heaps, buffers, and textures.
_Avoid_: VRAM, video memory, device memory
