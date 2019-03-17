### Background

Since SC Voice we have audio support. Now we can add human-read audio.

### Equipment
- Mic: Rode Procaster
- USB sound card: Scarlett 2i2 Focusrite

### Recording Software
- Audacity on Ubuntu
- Install jackd for realtime kernel / correct niceness modifications
- ffmpeg

### Space
- Ensure recording environment is silent from external noise and internal reflections.
- Block all sound leakage points e.g. windows and construct a booth. Cf. [Booth Junky](https://www.youtube.com/playlist?list=PLzEW-dm_vsRv6mOXrHdn1yby0UXZFftKw)
- Note audio book recording techniques Cf. [Open Book Audio](https://www.youtube.com/channel/UCTzUDuBF-HyouzAaS95Uorw)

### Reading
- Revise translations during reading.
- Only read sutta title, not numbers, vaggas, etc. (Let system handle these.)
- Do both Pali and English.
- Check for clipping and artifacts, plosives and modify recording technique accordingly
- Export `flac` files from Audacity at lossless
- Sampling Rate: 44100Hz
- Naming convention: `en/sujato/sujato/sn1.1.flac` for whole sutta and `en/sujato/sujato/sn1.1_3v2.flac` for any retakes of segments if needed. No version number implies version 1. If only 1 version exists, implies latest.
- Create all empty .flac files beforehand and then they just get overwitten in audacity.

### Storage for in-progress work / Transport
- Upload and share recorded files + aeneas out to wasabi bucket in Australia using [cyberduck](https://cyberduck.io) or [AWS CLI](https://aws.amazon.com/cli/)

### Processing
-  Use [Aeneas](https://www.readbeyond.it/aeneas/) to create JSON timing map for segments.
-  Michael has written a tool for postprocessing and encoding using node.js called sotam-odahati that does these steps:
    1. ffmpeg transcode FLAC to WAV 32-bit little endian mono s32le
    2. Reafir eq High pass: 85Hz Low Pass: 18kHz
    3. ffmpeg normalize EBUR128 to -19 LUFS, 6.0 LU, -0.5dB peak Cf. [Normalisation Debate](https://auphonic.com/blog/2013/01/07/loudness-targets-mobile-audio-podcasts-radio-tv/)
    4. Tune eq to recorder's voice Cf. [Recording an Audiobook - Episode 4 - EQ](https://www.youtube.com/watch?v=SbrDcEv-rvI&t=420s)
    5. Noise reduction. Reafir Subtract at present but below are other possibilities:
      * [Reafir subtract VST](https://www.reaper.fm/reaplugs/) (free, works very well but must detect silences which I have done)
      * [Izotope RX7 VST](https://splice.com/plugins/9727-rx-7-standard-vst-au-by-izotope) (paid, works wonders for breath control and click removal, industry standard)
      * [Accusonus ERA-N](https://accusonus.com/products/audio-repair/era-noise-remover) VST (only works in Windows, paid, but has good results)
      * [rnnoise](https://github.com/xiph/rnnoise) is amazing for sound restoration but makes it sound a bit like a phone.
      * [noise repellant](https://github.com/lucianodato/noise-repellent) Does not have good results yet, but is a possibility if development is successful
    6.  Compressor using Reafir Comp only if needed - ebur128 normalisation probably achieves what we want without a compressor

- Segment files based on JSON map (for web).
  1. Sort out silences between segments for flow and trim end + beginning silences accordingly
  2. Transcode sutta and segment. See [Encoding results](https://www.xaprb.com/blog/2016/02/21/best-itunes-mp3-format/) and [Opus for audiobook](http://zderadicka.eu/opus-audio-codec-for-audio-books-and-more/):
    * .webm opus 32kbps vbr mono quality 10
    * .ogg opus 32kbps vbr mono quality 10 
    * .mkv opus 32kbps mono quality 10 (I think .webm is container for this and we don't need .mkv) 
    * .ogg vorbis 96kbs cbr -qscale:6
    * .webm vorbis 96kbs cbr -qscale:6
    * .mp3 mono vbr 64kbps-96kbs

### Preservation
- Maintain archive of:
  1. raw `flac` files:
    * whole sutta pre-processing
    * post-processing whole sutta
    * segments in wasabi and DigitalOcean Object storage as it has built in CDN and will allow anyone around the world to download the FLACs at a good speed
  2. Processed .webm `opus` files (whole sutta and segmented) in DigitalOcean object storage

### Naming
- File names should be fully explicit, i.e. don’t rely on folders.
- Ajahn Sujato's suggestion:
    1. File names follow: language iso/author/reader/sutta number, eg. `en/sujato/mn1`
    2. Separate segment numbers with colon, eg. `en/sujato/sujato/sn1.1:1`
- Michael's suggestion: non-bash characters (underscore instead of colon), regex splittable underneath sutta as folder. With step and version appended while being worked on:
    1. In recording step `en/sujato/sujato/sn1.1.flac` for whole sutta and `en/sujato/sujato/sn1.1_3v2.flac` for any retakes of segments if needed. No version number implies version 1. If only 1 version exists, implies latest.
    2. In later phase `suttaname/author/suttaname-segment_number-isolang-author-step-codec-version` 
        e.g. `sn1.1/sujato/sn1.1-2_4-en-sujato-final-flac-v2.flac`
    3. This allows gnu sort by version (to only copy latest version), has sutta name in file without creating a folder that will take forever to load, folder structure per sutta, and will sort in default filename sorts.
