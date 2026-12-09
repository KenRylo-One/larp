# LARP

LARP runs an Xbox title on a PC: it loads the title, emulates its system calls, and translates its graphics work to D3D12 or Vulkan.

## Memory

**Host memory**:
RAM that the `larp.exe` process itself owns, apart from the title: caches, translation output, pipeline work, and bookkeeping. It includes memory that drivers and runtimes allocate inside the process.
_Avoid_: RAM, process memory, system memory

**Installed memory**:
The total RAM of the PC. LARP sets limits from it. It is not host memory, which is only the part that `larp.exe` owns.
_Avoid_: installed RAM, system memory, physical memory

**Title memory**:
Memory that the emulated title reserves and commits through the emulated system calls.
_Avoid_: Guest memory, game memory, xmem

**GPU memory**:
Memory on the graphics adapter that LARP allocates for the title's resources: heaps, buffers, and textures.
_Avoid_: video memory, device memory

**VRAM**:
The total memory of the graphics card. LARP sets limits from it. It is not GPU memory, which is only the part that LARP allocates.
_Avoid_: card size, adapter memory, dedicated video memory

**Kept texture**:
A streamed texture with no users that LARP keeps on the card for a later read. Trim drops kept textures first, least recently kept first.
_Avoid_: cached mip, spare texture

**Room**:
The free space in the streamed textures' heaps that the next streamed texture can take with no new heap. Free bytes in holes that no next texture fits are not room.
_Avoid_: free space, free bytes, headroom

**Budget**:
The GPU memory that LARP lets the title's work use: the lower of the system's budget for the process and the budget the launch names. Budget alone never means the stream budget.
_Avoid_: VRAM budget, limit

**Stream budget**:
The cap on the memory for the title's streamed textures and geometry. The launch names it, or LARP sets it from the size of the card. It is not the budget.

**Target**:
The GPU memory use that LARP aims to stay at or under: the budget less a margin. "Over" always means over the budget or over the target, never a mix of the two.
_Avoid_: soft limit, headroom
