# PHQM for FFmpeg

This repository preserves the [October 26, 2019 ffmpeg-devel submission](https://ffmpeg.org/pipermail/ffmpeg-devel/2019-October/252140.html) of the PHQM video filter and its OpenCV image-hash helpers. The [follow-up on the mailing list](https://ffmpeg.org/pipermail/ffmpeg-devel/2019-October/252151.html) describes a two-input comparison between a reference and an encode.

[Download the historical patch](0001-add-phqm-filter-and-img_hash.patch) · [Checksums](SHA256SUMS) · [Related Objective Perceptual Analysis archive](https://github.com/groovybits/objective_perceptual_analysis)

## What was preserved

The patch contains the unified diff from the public mailing-list archive. It changes four FFmpeg files and adds three files under `libavfilter`, totaling 485 insertions. The three new files are `img_hash.cpp`, `img_hash.h` and `vf_phqm.c`.

The archive extraction excludes the email envelope, message body and signature. Three blank context lines had their leading diff space restored. The source notices and attribution are retained. The [later PHQM diff in the codec test project](https://github.com/groovybits/objective_perceptual_analysis/blob/6ffa0534f9eab6f9492138783381e25c6b057004/ffmpeg_phqm.diff) is a separate historical version.

## Verification

The four pre-existing files at [FFmpeg commit c6e01ebe411e6498552b2ef73b45aaef124d2264](https://github.com/FFmpeg/FFmpeg/commit/c6e01ebe411e6498552b2ef73b45aaef124d2264) matched the original preimage hashes. The diff passed an indexed apply check, an actual indexed apply and a reverse check in an isolated tree containing those four files. All seven resulting Git blob IDs matched the prefixes recorded in the submission.

| Path | Before | After |
| --- | --- | --- |
| Changelog | 316589e336 | 4a22f77d37 |
| configure | 8413826f9e | e231d359bb |
| libavfilter/Makefile | 63d2fba861 | 645e232b3e |
| libavfilter/allfilters.c | e4186f93db | f0fcaad235 |
| libavfilter/img_hash.cpp | New | 35dca0ca6a |
| libavfilter/img_hash.h | New | 76f55c3013 |
| libavfilter/vf_phqm.c | New | 0930386b10 |

To check from a local clone of this archive, use a fresh FFmpeg directory.

```sh
shasum -a 256 -c SHA256SUMS
patch_file="$PWD/0001-add-phqm-filter-and-img_hash.patch"
git clone https://github.com/FFmpeg/FFmpeg.git ffmpeg-2019
git -C ffmpeg-2019 checkout --detach c6e01ebe411e6498552b2ef73b45aaef124d2264
git -C ffmpeg-2019 apply --check --index "$patch_file"
git -C ffmpeg-2019 apply --index "$patch_file"
git -C ffmpeg-2019 diff --cached --stat
git -C ffmpeg-2019 apply --reverse --check --index "$patch_file"
```

This is a source archive. The checks establish patch integrity and historical applicability. Compilation, runtime behavior and compatibility with current FFmpeg releases have not been tested here.

## License

The new source files carry GNU Lesser General Public License version 2.1 or later notices. [COPYING.LGPLv2.1](COPYING.LGPLv2.1) is the [license text from the checked FFmpeg revision](https://github.com/FFmpeg/FFmpeg/blob/c6e01ebe411e6498552b2ef73b45aaef124d2264/COPYING.LGPLv2.1). Original notices apply.
