## RAudio

|Name | Parameters | Purpose |
|-----|------------|---------|
|[InitAudioDevice](raylib.InitAudioDevice) | |Initialize audio device |
|[CloseAudioDevice](raylib.CloseAudioDevice) | |Close the audio device for all contexts |
|[IsAudioDeviceReady](raylib.IsAudioDeviceReady) | |Check if the audio device has been initialized successfully |
|[SetMasterVolume](raylib.SetMasterVolume) |**volume**=1.0 |Set master volume (listener), 0.0 to 1.0 |
|[GetMasterVolume](raylib.GetMasterVolume) | |Get master volume (listener) |
|[LoadWave](raylib.LoadWave) |**fileName** |Load wave data from file.  Returns null on failure |
|[LoadWaveFromMemory](raylib.LoadWaveFromMemory) |**fileType**, **fileData**, **dataSize** |Load wave from a RawData buffer.  fileType is the file extension in lower case, e.g. ".wav".  dataSize limits how many bytes are used (0 or more than the buffer's length uses all of it).  Returns null on failure |
|[CreateWave](raylib.CreateWave) |**frameCount**, **sampleRate**, **sampleSize**, **channels**, **samples** |Create a Wave from samples: frameCount frames at sampleRate Hz, with sampleSize 8, 16 or 32 (float) bits and the given number of channels.  samples is a RawData of exactly that size, or a list of frameCount * channels values.  Returns null if they don't agree |
|[IsWaveValid](raylib.IsWaveValid) |**wave** |Check if wave data is valid (data loaded and parameters) |
|[UnloadWave](raylib.UnloadWave) |**wave** |Unload wave data |
|[LoadWaveSamples](raylib.LoadWaveSamples) |**wave** |Get the samples of wave as a RawData of 32-bit floats (frameCount * channels of them, channels interleaved), normalized to the range -1 to 1.  Returns null if wave is invalid |
|[UnloadWaveSamples](raylib.UnloadWaveSamples) |**samples** |Release the RawData returned by LoadWaveSamples early, leaving it empty (optional; it is freed automatically otherwise) |
|[ExportWave](raylib.ExportWave) |**wave**, **fileName** |Export wave data to file; returns true on success |
|[WaveCopy](raylib.WaveCopy) |**wave** |Copy a wave to a new wave |
|[WaveCrop](raylib.WaveCrop) |**wave**, **initFrame**=0, **finalFrame**=100 |Crop wave in place to the frames from initFrame up to (not including) finalFrame.  Does nothing if the range is invalid |
|[WaveFormat](raylib.WaveFormat) |**wave**, **sampleRate**=44100, **sampleSize**=16, **channels**=2 |Convert wave in place to the given sampleRate (Hz), sampleSize (8, 16 or 32 bits) and number of channels |
|[LoadMusicStream](raylib.LoadMusicStream) |**fileName** |Load music stream from file.  Returns null on failure |
|[LoadMusicStreamFromMemory](raylib.LoadMusicStreamFromMemory) |**fileType**, **data**, **dataSize** |Not yet implemented: always returns null |
|[IsMusicValid](raylib.IsMusicValid) |**music** |Check if music stream is valid (context and buffers initialized) |
|[UnloadMusicStream](raylib.UnloadMusicStream) |**music** |Unload music stream |
|[PlayMusicStream](raylib.PlayMusicStream) |**music** |Start music playing (open stream) from beginning |
|[IsMusicStreamPlaying](raylib.IsMusicStreamPlaying) |**music** |Check if music is playing |
|[UpdateMusicStream](raylib.UpdateMusicStream) |**music** |Update (re-fill) music buffers if data already processed; call this every frame while music is playing |
|[StopMusicStream](raylib.StopMusicStream) |**music** |Stop music playing (close stream) |
|[PauseMusicStream](raylib.PauseMusicStream) |**music** |Pause music playing |
|[ResumeMusicStream](raylib.ResumeMusicStream) |**music** |Resume music playing |
|[SeekMusicStream](raylib.SeekMusicStream) |**music**, **position**=0 |Seek music to a certain position (in seconds) |
|[SetMusicVolume](raylib.SetMusicVolume) |**music**, **volume**=1.0 |Set volume for music (1.0 is max level) |
|[SetMusicPitch](raylib.SetMusicPitch) |**music**, **pitch**=1.0 |Set pitch for music (1.0 is base level) |
|[SetMusicPan](raylib.SetMusicPan) |**music**, **pan**=0.0 |Set pan for music (-1.0 left, 0.0 center, 1.0 right) |
|[GetMusicTimeLength](raylib.GetMusicTimeLength) |**music** |Get music time length (in seconds) |
|[GetMusicTimePlayed](raylib.GetMusicTimePlayed) |**music** |Get current music time played (in seconds) |
|[LoadSound](raylib.LoadSound) |**fileName** |Load sound from file.  The entire file is loaded into memory (no streaming).  Returns null on failure |
|[LoadSoundFromWave](raylib.LoadSoundFromWave) |**wave** |Load sound from wave data.  The data is copied, so wave is unaffected and can be unloaded independently |
|[LoadSoundAlias](raylib.LoadSoundAlias) |**source** |Load a sound alias: a clone of source that shares its sample data, so it can play at the same time.  The alias keeps source alive; unload it with UnloadSoundAlias |
|[IsSoundValid](raylib.IsSoundValid) |**sound** |Check if sound is valid (data loaded and buffers initialized) |
|[UnloadSound](raylib.UnloadSound) |**sound** |Unload sound and its sample data |
|[UnloadSoundAlias](raylib.UnloadSoundAlias) |**alias** |Unload a sound alias (does not free the shared sample data) |
|[PlaySound](raylib.PlaySound) |**sound** |Play a sound |
|[StopSound](raylib.StopSound) |**sound** |Stop playing a sound |
|[PauseSound](raylib.PauseSound) |**sound** |Pause a sound |
|[ResumeSound](raylib.ResumeSound) |**sound** |Resume a paused sound |
|[IsSoundPlaying](raylib.IsSoundPlaying) |**sound** |Check if sound is playing |
|[UpdateSound](raylib.UpdateSound) |**sound**, **data**, **frameCount** |Update sound buffer with new data from a RawData.  The data format must match the sound's stream sampleSize and channels (by default 32-bit float, stereo); frameCount must be greater than 0 and not exceed the sound's frameCount |
|[SetSoundVolume](raylib.SetSoundVolume) |**sound**, **volume**=1.0 |Set volume for a sound (1.0 is max level) |
|[SetSoundPitch](raylib.SetSoundPitch) |**sound**, **pitch**=1.0 |Set pitch for a sound (1.0 is base level) |
|[SetSoundPan](raylib.SetSoundPan) |**sound**, **pan**=0.0 |Set pan for a sound (-1.0 left, 0.0 center, 1.0 right) |
|[LoadAudioStream](raylib.LoadAudioStream) |**sampleRate**=44100, **sampleSize**=32, **channels**=1 |Load an audio stream, to play PCM data you supply with UpdateAudioStream.  sampleRate is in Hz; sampleSize is 8, 16 or 32 (float) bits |
|[IsAudioStreamValid](raylib.IsAudioStreamValid) |**stream** |Check if an audio stream is valid (buffers initialized) |
|[UnloadAudioStream](raylib.UnloadAudioStream) |**stream** |Unload audio stream |
|[UpdateAudioStream](raylib.UpdateAudioStream) |**stream**, **data** |Update audio stream buffers with data, a list of sample values (ints for 8- or 16-bit streams, floats otherwise), with the channels interleaved for a stereo stream (left, right, left, ...).  Only one buffer of the stream is updated, and only once it has been processed: check IsAudioStreamProcessed first |
|[IsAudioStreamProcessed](raylib.IsAudioStreamProcessed) |**stream** |Check if any audio stream buffer requires refill |
|[PlayAudioStream](raylib.PlayAudioStream) |**stream** |Play audio stream |
|[PauseAudioStream](raylib.PauseAudioStream) |**stream** |Pause audio stream |
|[ResumeAudioStream](raylib.ResumeAudioStream) |**stream** |Resume audio stream playing |
|[IsAudioStreamPlaying](raylib.IsAudioStreamPlaying) |**stream** |Check if audio stream is playing |
|[StopAudioStream](raylib.StopAudioStream) |**stream** |Stop audio stream |
|[SetAudioStreamVolume](raylib.SetAudioStreamVolume) |**stream**, **volume**=1.0 |Set volume for audio stream (1.0 is max level) |
|[SetAudioStreamPitch](raylib.SetAudioStreamPitch) |**stream**, **pitch**=1.0 |Set pitch for audio stream (1.0 is base level) |
|[SetAudioStreamPan](raylib.SetAudioStreamPan) |**stream**, **pan**=0.0 |Set pan for audio stream (-1.0 left, 0.0 center, 1.0 right) |
|[SetAudioStreamBufferSizeDefault](raylib.SetAudioStreamBufferSizeDefault) |**size**=4096 |Set the default buffer size (in frames) for new audio streams |

