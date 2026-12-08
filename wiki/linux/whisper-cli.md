# Whisper CLI

[Whisper CLI](https://github.com/vatsalaggarwal/whisper-cli) is a non-real-time offline
[speech](/wiki/audio_%28general%29.md) transcription software for [Linux](/wiki/linux.md)-based
operating systems which uses the
[Whisper API](/wiki/speech_recognition_and_synthesis.md#whisper-api).

## Setup

The Whisper CLI program can be installed from source as described
[on GitHub](https://github.com/vatsalaggarwal/whisper-cli).
Some [Linux](/wiki/linux.md) [package managers](/wiki/linux/package_manager.md) package Whisper CLI
in the `whisper.cpp` package.
Additionally, there may be GPU-specific packages like `whisper.cpp-vulkan` or `whisper.cpp-cuda`
which are quicker and more effective than the basic package and therefore should be preferred over
it.

### Configuration

By default, Whisper CLI does not provide a global default model path.
If no model path is specified, `./models/ggml-base.en.bin` will be used.

A custom default model path can be defined using a [shell](/wiki/linux/shell.md) alias.

It is recommended to store model files in `~/.local/share/whisper-cli/`.

The following example defines an alias using the German Large V3 Turbo model with Q5_0 quantization.
The model path can be adjusted to use any other compatible model.

```sh
alias whisper="whisper-cli -m ~/.local/share/whisper-cli/ggml-large-v3-turbo-german-q5_0.bin"
```

Once the alias has been defined, an audio file can be transcribed without explicitly specifying the
model path.
For example, to transcribe a German audio file and save the transcription as a plain text file, run
the following command.

```sh
whisper -f audio.mp3 -l de -otxt
```

## Usage

This section addresses the usage of Whisper CLI.

### Basic Usage

This section adresses the basic usage.
However, it is recommended to follow the configuration, which simplifies the commands as shown in
the [corresponding section](#configuration).

Whisper CLI can be used to transcribe an [audio](/wiki/audio_%28general%29.md) file as shown in the
following command.
In this example, `<model-path>` is the path to the Whisper model and `<audio-path>` is the path to
the audio file.

```sh
whisper-cli -m <model-path> -f <audio-path>
```

The language of the audio can be explicitly specified using the `-l` option.
For example, `-l de` specifies German.

```sh
whisper-cli -m <model-path> -f <audio-path> -l de
```

Additionally, the transcription can be saved as a plain text (`.txt`) file using the `-otxt` option.

```sh
whisper-cli -m <model-path> -f <audio-path> -l de -otxt
```
