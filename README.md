# windows_tts

A simple and easy-to-use text-to-speech(TTS) library for Windows.

## Getting started

Add Dependency
```rust
[dependencies]
windows_tts = "0.2"
```


## Usage
```rust
use windows_tts::tts;

tts("test", None);  // `None` defaults to a speed of -3.
```

# How It Works

1. Import the `tts` functions:
    ```rust
    use windows_tts::tts
    ```
2. Call `tts` with the text you want to convert to speech, and the speed in which it will read out:
    ```rust
    tts("this is a test", Some(3));
    ```

That's it! Your text will be spoken using Windows' build-in TTS engine.

Note

🚨 This crate only works on Windows.

