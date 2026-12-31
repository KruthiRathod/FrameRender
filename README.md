# FrameRender v0.1.0

A local functional CLI to assemble an explicitly chosen consecutive image-file sequence into a verified lossless video. It is not a 3D renderer, image generator, automatic frame-rate detector, HDR mastering tool or timeline editor. No network, paid access, GUI, assets or executable installer.

## Run

Python 3.10+ and FFmpeg/FFprobe on PATH (FFmpeg 5.1+ with PNG encoder/decoder, rawvideo and MOV support; local verification on 7.1.6). No third-party Python dependencies. Extract the source, open a terminal (PowerShell on Windows is convenient for literal percent patterns) and run:

```sh
python -m framerender --version
python -m framerender assemble --pattern "D:/Render/Shot001_%04d.png" --in 1001 --out 1121 --fps 24000/1001 --output "C:/Exports/Shot001.mov"
```

The example selects **exactly file numbers 1001 through 1120** (IN inclusive, OUT exclusive), 120 consecutive files at the explicitly declared rational frame rate. This is the actual image filename number, not zero-based position in a sorted folder listing. `%04d` means minimum four numeric digits, `%d` unpadded. One placeholder in the filename is required. No wildcard scanning, guessed sequence starts, auto-reordering, missing-frame fills, duplicate-frame generation or reads beyond OUT. Use conventional absolute paths on other platforms. `--fps` is required; `23.976` is the exact decimal 2997/125, not the standard 24000/1001 rate; provide `24000/1001` explicitly when intended.

The output must be a new `.mov` filename in an existing directory supporting same-filesystem hard links (e.g. ordinary NTFS/ext4/APFS); an unsupported filesystem is refused instead of replacing or exposing a partial file. The output holds **lossless PNG-coded RGB/RGBA** video, no audio. This codec can be large and not universally playable or supported in all editors. There is no hidden H.264/YUV conversion. Use the CLI receipt in stdout for verification details. Exit `0` means verified and published; `2` refused/error, `130` interrupted. Child processes use local files without network protocols.

## Strict supported image scope

- Ordinary standalone **untagged 8-bit truecolor RGB (PNG color type 2)** or **native RGBA (type 6)** PNG only; every file must have identical raster and channel format. Maximum raster 16,384 per axis and 100 million pixels, and 1,000,000 selected files. PNG chunk lengths/CRC, signature, required IHDR/IDAT/IEND, and single-image structure checked; decoder must yield exactly one frame per file. No APNG animation, palette, grayscale, 16-bit, transparency-key RGB (`tRNS`), malformed chunks or unexpected critical chunks. Native RGBA alpha values are preserved in verified decoded pixels; alpha-premultiplication/display semantics are not inferred.
- **EXR, HDR, scene-linear/float, ICC profiles and tagged transfer/color-managed PNG are explicitly rejected**, rather than guessing color-space conversions, converting bit depths or claiming an HDR/color-managed master. This initial version rejects PNG color/gamma/chromaticity/ICC/significant-bit/HDR chunks (`iCCP`, `sRGB`, `gAMA`, `cHRM`, `cICP`, `mDCv`, `cLLi`, `sBIT`), including common tagged SDR PNGs. The tool verifies stored pixel sample values only. It also refuses unsupported orientation/geometry metadata (`eXIf`, `oFFs`, `sCAL`, `pCAL`) and non-square/unknown physical pixel dimensions. Equal X/Y density may be ignored as non-geometric metadata. Other ancillary non-pixel metadata is not archived into the MOV. Future verified color-managed/EXR handling is separate work.
- For suitable inputs, original RGB/RGBA decoded bytes are read without a color conversion, and output is decoded in the same format/size. No scaling, cropping, grading, alpha removal or fabricated frames. The MOV duration is exactly the frame count divided by the supplied FPS, presentation starts at zero with explicit integer-tick PTS, and every frame has one exact interval. All output frame sizes and SHA-256 values must match the ordered source sequence.
- Missing files or unsupported inputs are refused as a unit; no final video is published. Potential malformed PNGs that pass structural checks still have to decode cleanly; this is not a complete PNG compliance or security validator. Use trusted local media and maintained FFmpeg builds.

## Verification and source safety

For each explicitly named file, FrameRender checks regular local-file status, SHA-256 and unchanged filesystem identity/size/timestamps while snapshotting the exact bytes into a temporary concatenated PNG stream. It confirms decoded count, native pixel format/raster, and per-frame raw pixel SHA-256. It encodes a temporary candidate and verifies one video stream/no audio, actual PNG codec, every explicit and best-effort decoded PTS/duration, exact declared/average FPS, exact stream duration, decoded raster/channel format, frame count and pixel hash sequence. Every original is rechecked for SHA-256 and unchanged ordinary stat identity. Only after all checks pass is the final path created by an atomic no-overwrite hard link. Existing files and links are never replaced. Temporary files owned by the tool are cleaned up; an interruption immediately after final linking can leave an already verified output even without a success receipt.

The receipt includes output file SHA-256, each selected filename and source-byte SHA-256, each raw decoded pixel SHA-256, ordered hash-sequence digest, explicit frame range/rate, exact output frame count and rational timing, and source-unchanged flags. File reads may update ordinary access timestamps. This is not a defense against malicious concurrent filesystem replacement. Real sequences may take significant disk/time/memory because staged PNG bytes, encoded output and multiple decoder passes are required. No test used any user project material. Do not send local file paths and hashes to public services without review.

## Test

```sh
python -m unittest discover -s tests -v
```

Tests generate synthetic PNGs with deterministic original RGB/RGBA values, then run the real FFmpeg assembly path and independently compare the output raw decoded bytes directly to the generated input pixel bytes. Unit tests cover missing frames, fraction/decimal FPS, CRC, unsupported EXR/color/alpha metadata, image compatibility, source-change/no-overwrite guards, and exact timing verifier. FFmpeg-dependent cases skip when FFmpeg/FFprobe/PNG encoder are absent. Windows/Ubuntu Python 3.10/3.12 CI configuration included; hosted CI and physical/platform tests are not claimed as complete.

Copyright © 2027 Kruthik Rathod. No open-source licence has been granted in this source package. Public visibility alone does not grant redistribution rights.
