# Audio-Anchor

Import `visual_to_audio` to turn a square grayscale image into a block of audio. Pass rows of integer pixel values from 0 to 255, or send a packed frame from any language. **Only the visual input format is anchored.** The renderer returns the sample rate, channel count, sample format and number of audio frames with the PCM bytes. [VXY1 input protocol](protocol/VXY1.md)

## Install

On Windows x64 with Python 3.9 or newer, download the [prebuilt wheel](dist/audio_anchor-0.1.0-py3-none-win_amd64.whl) using GitHub’s **Download raw file** button. From any Command Prompt, assuming the wheel is in Downloads, run

```cmd
py -m pip install "%USERPROFILE%\Downloads\audio_anchor-0.1.0-py3-none-win_amd64.whl"
```

For a source install, use a C11 compiler and an authenticated Git checkout. From the repository root run `python -m pip install .`. For the standalone Windows application, download and extract [XY400 Sound GUI v6](dist/XY400_SoundGUI_v6_Windows_x64.zip), then launch `run.cmd`. Its C sources are in [gui/v6/src](gui/v6/src).

## Render a still image

```python
import wave
from audio_anchor import visual_to_audio

block = visual_to_audio([[0, 64], [128, 255]], blocks=100)
with wave.open("visual.wav", "wb") as wav:
    wav.setparams((block.channels, 2, block.sample_rate, 0, "NONE", ""))
    wav.writeframes(block.pcm)
```

A one-shot call starts from a black reference frame. The optional `blocks` argument holds the image for that many synthesis blocks. At the shipped profile’s 400 updates/s, the example writes 0.25 seconds. Motion triggers sound, so a held image lets the synthesized sound decay.

## Render successive frames

```python
from audio_anchor import Renderer, pack_frame

with Renderer() as renderer:
    for pixels in (bytes([0, 0, 0, 0]), bytes([0, 64, 128, 255])):
        packet = pack_frame(2, pixels)
        block = renderer.render(packet)
        # Pass block.pcm and its format metadata to your audio sink.
```

Keep a renderer per stream to carry synthesis history between frames. `reset()` starts that stream from black again. Rendering runs entirely in memory without an audio device or GUI. C clients can use the same packet with [audio_anchor.h](native/audio_anchor.h). Build the adapter with the three portable GUI source units `sound.c`, `sound_fx.c` and `hadamard.c`, and link the system math library where required.

### Shipped rendering profile

Version 0.1.0 area-averages each input into an 8×8 plane, then runs the default vertical, horizontal and 2D Walsh transforms and the v6 sound synthesizer. It emits 120 stereo frames per visual update at 48 kHz, interleaved signed 16-bit little-endian PCM in Python. Grayscale quantization and area averaging can map different pictures to the same sound. The GUI supplies the interactive nine layer slots and sound controls. The importable function uses the default profile.

## Original reversible benchmark

Audio-Anchor encodes an 8×8 binary image as a mono PCM waveform and decodes the image from its samples. The native C11 benchmark runs a generator, encoder and decoder on three physical cores sharing one L3 cache.

The initial Windows x64 benchmark measured **2,488,067.3 frame pairs/s** in four uncapped bursts. Each pair exercised both round-trip orders. All 8,388,608 uncapped round trips were exact, and all 12,800 paced round trips met their 2.5 ms deadline. The 44.1 kHz audio format stayed fixed throughout the CPU test.

[Initial benchmark anchor, seeds and timing](benchmarks/xy400-trio-ratesigma-v1.md) · [Windows x64 runner](dist/XY400_Trio_RateSigma_v1_Windows_x64.zip) · [Build instructions](benchmarks/runner-guide.txt) · [Source](src)
