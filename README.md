# pjm-segmentation

**Archived.** This copy is no longer maintained; use [crocosign/pjm-data](https://github.com/crocosign/pjm-data).

This repository is step 03 of the CrocoSign data pipeline extracted into its own project, with the same logic. The full pipeline (all eight steps) lives in [pjm-data](https://github.com/crocosign/pjm-data) under `dataset-processing/`, and that copy is canonical.

It cuts Polish Sign Language (PJM) videos into one clip per subtitle cue and publishes the clips with their captions as a WebDataset on Hugging Face. The source recordings come from the Open Repository of the PJM Corpus (Sign Language Linguistics Lab, University of Warsaw), which allows non-commercial use only.

## Where this fits

All repositories are under https://github.com/crocosign.

1. [pjm-data](https://github.com/crocosign/pjm-data): data preparation (this repository is step 03 of it)
2. [SpaMo-PJM](https://github.com/crocosign/SpaMo-PJM) and [Uni-Sign-PJM](https://github.com/crocosign/Uni-Sign-PJM): model training
3. [pjm-models](https://github.com/crocosign/pjm-models): inference
4. [croco-sign-backend](https://github.com/crocosign/croco-sign-backend) and [croco-sign-frontend](https://github.com/crocosign/croco-sign-frontend): web application

The resulting dataset is [croco-corp/pjm-data](https://huggingface.co/datasets/croco-corp/pjm-data) (29,932 video-sentence pairs, about 25 hours, 150 Deaf signers). Project site: https://crocosign.github.io

## Requirements

- [uv](https://docs.astral.sh/uv/) and Python 3.10 or newer (`.python-version` pins 3.10)
- `ffmpeg` built with NVENC, and an NVIDIA GPU. Videos are re-encoded with `h264_nvenc`; there is no CPU path.
- A Hugging Face token with write access to the target dataset repository (the `HF_TOKEN` environment variable or a cached login)

```bash
uv sync
```

## Input

A CSV with these columns (all required):

| Column | Meaning |
|---|---|
| `video_id` | Integer. Used in the clip key |
| `video_url` | URL of the video |
| `subtitles_url` | URL of the WebVTT file |
| `speaker_side` | `left`, `right`, or anything else for a single signer |

## Run

Run from the repository root. `main.py` adds `./src` to the path relative to the working directory.

```bash
uv run python main.py --csv-path INPUT.csv --hf-repo YOUR_NAME/pjm_segments \
  --max-workers 4 --files-per-shard 500
```

Options, with defaults: `--hf-repo croco-corp/pjm_segments`, `--offset-millis 100`, `--max-workers 4`, `--output-dir logs/`, `--files-per-shard 500`, `--gop 2`, `--bf 0`, `--loglevel INFO`, `--start_shard 0`. Note the underscore in `--start_shard`. It only sets the number of the first shard and does not skip records that were already processed.

For each record the pipeline downloads the video and the VTT, re-encodes the video with a short GOP and no B-frames so that cuts by stream copy land close to cue boundaries, and cuts one clip per cue. Each cue start is moved earlier by `--offset-millis`.

## Output

- WebDataset shards `train-NNNNNN.tar`, uploaded to the Hugging Face dataset repository as they fill. Each sample is `{key}.mp4` and `{key}.txt` (caption, UTF-8). The key is `{video_id:03d}_{cue_index:03d}_{L|R|M}`.
- `logs/failed_records.csv` and `logs/failed_segments.csv` (or whatever `--output-dir` is).

## Caveats

- The `.mp4` entries hold MPEG-TS bytes (`ffmpeg -f mpegts`), not an MP4 container. Audio is removed.
- The default `--hf-repo` is `croco-corp/pjm_segments`, while the crop step in [crop-params](https://github.com/croco-corp/crop-params) defaults to `croco-corp/pjm-segments` (hyphen). Pass the name explicitly in both.
- `main.py` prints `sys.path` on start. This is leftover debug output.
- The `__main__` blocks in `src/segmentation/processing.py` and `transfer.py` are manual smoke tests and write to a personal Hugging Face repository. Do not run them.

## License

No licence here: build on [pjm-data](https://github.com/crocosign/pjm-data), which is under MIT.

The source corpus is non-commercial only.
