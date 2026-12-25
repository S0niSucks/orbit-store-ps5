# Native Audio

## Overview

The native app mixes recorded interface cues and directory-backed background music into stereo output.

## Interface

- `SoundBank` loads recorded variants for named cues and queues cue playback. `CueEvent` carries the cue, preferred sound set, pitch, pan, and gain. [cues.hpp:SoundBank] [cues.hpp:CueEvent]
- `Mixer` accepts playback and gain commands from the game thread and renders interleaved 48 kHz stereo signed 16-bit samples on the audio thread. [mixer.hpp:Mixer]
- `StreamRing` passes stereo float frames between one producer and one consumer. `MusicTrack` decodes in-memory Vorbis. `MusicPlayer` maintains the playlist and supplies decoded frames to the mixer. [stream_ring.hpp:StreamRing] [music.hpp:MusicTrack] [music.hpp:MusicPlayer]
- `decode_wav` returns interleaved stereo float samples and reports invalid or unsupported input. [wav.hpp:decode_wav]

## Invariants

- Clip descriptors and immutable samples must outlive queued playback and active voices. Command posting never blocks or allocates. A full queue drops the command and increments the drop counter. [mixer.hpp:Clip] [mixer.cpp:Mixer::post]
- Attach a stream before the audio thread starts. When replacing it on the audio thread, keep the old ring alive for the interval stated in the mixer contract. [mixer.hpp:Mixer::attach_stream] [mixer.hpp:Mixer::swap_stream]
- Cue playback falls back from its preferred set to another set and then a cue-specific tone. Vorbis input must be nonempty 48 kHz mono or stereo. WAV input must be 48 kHz mono or stereo with 16- or 24-bit samples. Both decoders duplicate mono across channels. [cues.cpp:SoundBank::play] [music.cpp:MusicTrack::open] [music.cpp:MusicTrack::decode] [wav.cpp:decode_wav]

## Side Effects

- Sound-bank loading scans set directories and reads cue files. Playlist initialization scans the music directory and attaches a stream. Song selection reads recordings and logs skipped tracks. [cues.cpp:SoundBank::load] [music.cpp:MusicPlayer::init] [music.cpp:MusicPlayer::next_song]
- Rendering consumes queued commands and stream frames, writes output samples, and updates voice and underrun counters. [mixer.cpp:Mixer::render] [mixer.cpp:Mixer::render_chunk]

## Verification

Run `make test` from `app/` in the native build container.
