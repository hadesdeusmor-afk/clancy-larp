# Clancy Alex profile (16 GB + Xeon E5-2666 v3 + RTX 3070)

Fork of Clancy v1.8.6 tuned for a stable 30 FPS base frame rate on:

- Intel Xeon E5-2666 v3 (10 cores / 20 threads, AVX2)
- 16 GB DDR4-1866
- NVIDIA GeForce RTX 3070 8 GB
- 32 GB Windows page file on SSD (48 GB total commit)

XeSS frame generation is preserved. In Clancy, XeSS is the frame generator;
DLSS Quality is the upscaler feeding it. The launcher suggestion for this
hardware class is:

- Xbox Series S profile
- 1920x1080, DLSS Quality
- 30 FPS cap (base frames; XeSS 2x displays up to about 60 pictures/s)
- Intel XeSS 2x frame generation (downloaded by the launcher from Intel)
- Texture detail two levels down, 2000 MB streaming budget
- Object detail 0.5, grass 0.35, texture distance 0.5
- Crowd and traffic 25%
- "Make every known pipeline" and Ultra quality off

Runtime low-memory defaults on a 16 GiB PC (explicit variables still win):

- 1 pipeline compiler worker instead of 4
- 1 DirectStorage worker instead of 4
- 1 background pipeline worker after a drawn hold instead of 2
- At most 1,000 previously drawn pipelines kept resident instead of 6,000
- 32 MB placed-buffer heaps instead of 128 MB, so free heap space returns
  sooner
- Optional pipeline retention pauses when available physical RAM falls
  below 3 GiB, even if a large page file leaves commit headroom

v2 exists because v1 still reached 12.1 GB resident (15.5/16 GB system,
16 GB process commit) in the world and froze in pagefile thrashing.

v3 is pacing/code only, with no new visual cut: an 8 ms per-frame pipeline
wait budget on 16 GiB (a first-use pipeline is skipped once instead of
holding the frame), a drawn-only pipeline hold by default (the rest is made
at the lowest priority beside the title), 16 MB texture heaps, 16 MiB
DirectStorage staging, process priority on, and at most 5 texture upgrades
a frame so streaming work is spread across frames.

The release build uses `target-cpu=x86-64-v3`, which the Xeon E5 v3 supports.

## Test protocol

1. Install this build in a new folder. Do not overwrite the working install.
2. Run `nvidia-shader-heap.cmd` as administrator once.
3. Open the launcher, accept the new recommendation, and confirm XeSS is
   present under Game > Status (use Get if it is missing).
4. Close browsers and overlays. Start the game and let the first pipeline
   compilation finish without alt-tabbing repeatedly.
5. In the city, drive the same route for two minutes. Press F9 and record
   base FPS, displayed FPS, 1% low, CPU/GPU frame times, RAM and VRAM.
6. Success target: base frame time at or below 33.3 ms most of the time,
   no crash during loading, and no long pagefile-thrash freezes. XeSS 2x
   should then show roughly 55-60 pictures/s. If the base is below 30,
   XeSS cannot create the missing simulation/render frames; send the F9
   screenshot and the log zip from the launcher for the next tuning pass.

This package contains no game files and no Intel/NVIDIA/AMD DLLs. The
launcher downloads those components from their vendors and checks hashes.
