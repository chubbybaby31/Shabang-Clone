# Audio fingerprinting test pack

All audio is synthetic and generated specifically for this test pack.
The three files in catalog/ are reference tracks. Index only that directory.
Every WAV is mono, 11,025 Hz, signed 16-bit PCM. Catalog tracks are 24 seconds
and queries are exactly 5 seconds.

Start with queries/amber_clean.wav and queries/amber_noisy_10db.wav for the
spectrogram comparison. They contain the same five seconds. The 0 dB version
mixes in noise with the same RMS level as the signal. For a rough phone-quality
simulation, the band-limited clips also use downsampling and coarse quantization.

expected-results.csv gives the source track and true offset for each query.
NO_MATCH means no reference track should be returned. Offsets are rounded to the
nearest audio sample when creating the clips. Your estimated offset will also
depend on the spectrogram hop size.

Use the clean clip as a first check. The degraded clips are progressively harder
inputs to measure against. These fixtures do not measure how well recognition
works with microphone recordings or across a real music catalog.
