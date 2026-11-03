## RAudio

|Name | Parameters | Purpose |
|-----|------------|---------|
|[InitAudioDevice](raylib.InitAudioDevice) | |Initialize audio device |
|[CloseAudioDevice](raylib.CloseAudioDevice) | |Close the audio device for all contexts |
|[IsAudioDeviceReady](raylib.IsAudioDeviceReady) | |Check if device has been initialized successfully |
|[SetMasterVolume](raylib.SetMasterVolume) |**volume**=1.0 |Set master volume (listener) |
|[GetMasterVolume](raylib.GetMasterVolume) | |Get master volume (listener) |
|[LoadWave](raylib.LoadWave) |**fileName** |Load wave data from file |
|[LoadWaveFromMemory](raylib.LoadWaveFromMemory) |**fileType**, **fileData**, **dataSize** |Load wave from memory buffer, fileType refers to extension: i.e. ".wav" WARNING: File extension must be provided in lower-case |
|[CreateWave](raylib.CreateWave) |**frameCount**, **sampleRate**, **sampleSize**, **channels**, **samples** | |
|[IsWaveValid](raylib.IsWaveValid) |**wave** |Check if wave data is valid (data loaded and parameters) |
|[UnloadWave](raylib.UnloadWave) |**wave** |Unload wave data |
|[LoadWaveSamples](raylib.LoadWaveSamples) |**wave** |Load samples data from wave as a floats array NOTE 1: Returned sample values are normalized to range [-1..1] NOTE 2: Sample data allocated should be freed with UnloadWaveSamples() |
|[UnloadWaveSamples](raylib.UnloadWaveSamples) |**samples** |Unload samples data loaded with LoadWaveSamples() |
|[ExportWave](raylib.ExportWave) |**wave**, **fileName** |Export wave data to file |
|[WaveCopy](raylib.WaveCopy) |**wave** |Copy a wave to a new wave |
|[WaveCrop](raylib.WaveCrop) |**wave**, **initFrame**=0, **finalFrame**=100 |Crop a wave to defined frames range NOTE: Security check in case of out-of-range |
|[WaveFormat](raylib.WaveFormat) |**wave**, **sampleRate**=44100, **sampleSize**=16, **channels**=2 |Convert wave data to desired format |
|[LoadMusicStream](raylib.LoadMusicStream) |**fileName** |Load music stream from file |
|[LoadMusicStreamFromMemory](raylib.LoadMusicStreamFromMemory) |**fileType**, **data**, **dataSize** |Load music stream from memory buffer, fileType refers to extension: i.e. ".wav" WARNING: File extension must be provided in lower-case |
|[IsMusicValid](raylib.IsMusicValid) |**music** |Check if music stream is valid (context and buffers initialized) |
|[UnloadMusicStream](raylib.UnloadMusicStream) |**music** |Unload music stream |
|[PlayMusicStream](raylib.PlayMusicStream) |**music** |Start music playing (open stream) from beginning |
|[IsMusicStreamPlaying](raylib.IsMusicStreamPlaying) |**music** |Check if any music is playing |
|[UpdateMusicStream](raylib.UpdateMusicStream) |**music** |Update (re-fill) music buffers if data already processed |
|[StopMusicStream](raylib.StopMusicStream) |**music** |Stop music playing (close stream) |
|[PauseMusicStream](raylib.PauseMusicStream) |**music** |Pause music playing |
|[ResumeMusicStream](raylib.ResumeMusicStream) |**music** |Resume music playing |
|[SeekMusicStream](raylib.SeekMusicStream) |**music**, **position**=0 |Seek music to a certain position (in seconds) |
|[SetMusicVolume](raylib.SetMusicVolume) |**music**, **volume**=1.0 |Set volume for music |
|[SetMusicPitch](raylib.SetMusicPitch) |**music**, **pitch**=1.0 |Set pitch for music |
|[SetMusicPan](raylib.SetMusicPan) |**music**, **pan**=0.0 |Set pan for music |
|[GetMusicTimeLength](raylib.GetMusicTimeLength) |**music** |Get music time length (in seconds) |
|[GetMusicTimePlayed](raylib.GetMusicTimePlayed) |**music** |Get current music time played (in seconds) |
|[LoadSound](raylib.LoadSound) |**fileName** |Load sound from file NOTE: The entire file is loaded to memory to be played (no-streaming) |
|[LoadSoundFromWave](raylib.LoadSoundFromWave) |**wave** |Load sound from wave data NOTE: Wave data must be unallocated manually |
|[LoadSoundAlias](raylib.LoadSoundAlias) |**source** |Load sound alias, clone sound from existing sound data, clone does not own wave data NOTE: Wave data must be unallocated manually and will be shared across all clones |
|[IsSoundValid](raylib.IsSoundValid) |**sound** |Check if sound is valid (data loaded and buffers initialized) |
|[UnloadSound](raylib.UnloadSound) |**sound** |Unload sound |
|[UnloadSoundAlias](raylib.UnloadSoundAlias) |**alias** |Unload a sound alias (does not deallocate sample data) |
|[PlaySound](raylib.PlaySound) |**sound** |Play a sound |
|[StopSound](raylib.StopSound) |**sound** |Stop reproducing a sound |
|[PauseSound](raylib.PauseSound) |**sound** |Pause a sound |
|[ResumeSound](raylib.ResumeSound) |**sound** |Resume a paused sound |
|[IsSoundPlaying](raylib.IsSoundPlaying) |**sound** |Check if sound is playing |
|[UpdateSound](raylib.UpdateSound) |**sound**, **data**, **frameCount** |Update sound buffer with new data PARAMS: [data], format must match sound.stream.sampleSize, default 32 bit float - stereo PARAMS: [frameCount] must not exceed sound.frameCount |
|[SetSoundVolume](raylib.SetSoundVolume) |**sound**, **volume**=1.0 |Set volume for a sound |
|[SetSoundPitch](raylib.SetSoundPitch) |**sound**, **pitch**=1.0 |Set pitch for a sound |
|[SetSoundPan](raylib.SetSoundPan) |**sound**, **pan**=0.0 |Set pan for a sound |
|[LoadAudioStream](raylib.LoadAudioStream) |**sampleRate**=44100, **sampleSize**=32, **channels**=1 |Load audio stream (to stream audio pcm data) |
|[IsAudioStreamValid](raylib.IsAudioStreamValid) |**stream** |Check if an audio stream is valid (buffers initialized) |
|[UnloadAudioStream](raylib.UnloadAudioStream) |**stream** |Unload audio stream and free memory |
|[UpdateAudioStream](raylib.UpdateAudioStream) |**stream**, **data** |Update audio stream buffers with data NOTE 1: Only updates one buffer of the stream source: dequeue -> update -> queue NOTE 2: To dequeue a buffer it needs to be processed: IsAudioStreamProcessed() |
|[IsAudioStreamProcessed](raylib.IsAudioStreamProcessed) |**stream** |Check if any audio stream buffers requires refill |
|[PlayAudioStream](raylib.PlayAudioStream) |**stream** |Play audio stream |
|[PauseAudioStream](raylib.PauseAudioStream) |**stream** |Play audio stream |
|[ResumeAudioStream](raylib.ResumeAudioStream) |**stream** |Resume audio stream playing |
|[IsAudioStreamPlaying](raylib.IsAudioStreamPlaying) |**stream** |Check if audio stream is playing |
|[StopAudioStream](raylib.StopAudioStream) |**stream** |Stop audio stream |
|[SetAudioStreamVolume](raylib.SetAudioStreamVolume) |**stream**, **volume**=1.0 |Set volume for audio stream (1.0 is max level) |
|[SetAudioStreamPitch](raylib.SetAudioStreamPitch) |**stream**, **pitch**=1.0 |Set pitch for audio stream (1.0 is base level) |
|[SetAudioStreamPan](raylib.SetAudioStreamPan) |**stream**, **pan**=0.0 |Set pan for audio stream |
|[SetAudioStreamBufferSizeDefault](raylib.SetAudioStreamBufferSizeDefault) |**size**=4096 |Default size for new audio streams |

