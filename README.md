# Audio Engine

Audio-Anchor encodes an 8×8 binary image as a mono PCM waveform and decodes the image from its samples. The native C11 benchmark runs a generator, encoder and decoder on three physical cores sharing one L3 cache.

The initial Windows x64 benchmark measured **2,488,067.3 frame pairs/s** in four uncapped bursts. Each pair exercised both round-trip orders. All 8,388,608 uncapped round trips were exact, and all 12,800 paced round trips met their 2.5 ms deadline. The 44.1 kHz audio format stayed fixed throughout the CPU test.

[Initial benchmark anchor, seeds and timing](benchmarks/xy400-trio-ratesigma-v1.md) · [Windows x64 runner](dist/XY400_Trio_RateSigma_v1_Windows_x64.zip) · [Build instructions](benchmarks/runner-guide.txt) · [Source](src)
