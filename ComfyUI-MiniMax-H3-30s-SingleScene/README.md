# MiniMax H3 — Fixed 6-Clip Motion Context Workflow for ComfyUI

[日本語版はこちら](#日本語)

This repository provides a one-queue ComfyUI workflow that generates a fixed six-clip MiniMax H3 Ref2VA video, carries the previous clip's last 22 video frames into the next clip, saves every completed clip as a checkpoint MP4, joins all visible frames, discards H3-generated audio, and attaches the original master audio to the final 719-frame video.

The workflow is designed for a 30-second performance video driven by one reference image and one master audio file. It uses only in-memory IMAGE connections between stages; it does not reload checkpoint MP4 files from disk.

> Status: the graph structure, node availability, 91 nodes, 185 links, audio ranges, Motion Context wiring, checkpoint chain, and 719-frame output have been validated. Treat the first full render on a new machine as a compatibility test because model builds, ComfyUI versions, VRAM, and custom-node versions vary.

## Features

- One Queue click generates all six clips sequentially.
- One reference image, master audio, prompt, width, and height are shared by all clips.
- Clip 1 generates 124 frames.
- Clips 2–6 generate 141 frames with 22 frames of video-only Motion Context, then remove the leading 22 frames to deliver 119 visible frames each.
- Ref2VA audio for each continuation includes the preceding 22-frame overlap from the original master audio.
- `context_latent`, `context_audio`, and Motion Context `audio_vae` are intentionally disconnected.
- Every visible clip is saved before the next clip is allowed to start.
- The six visible IMAGE batches are joined into exactly 719 frames at 24 fps: about 29.958 seconds.
- H3-generated audio is not decoded. Checkpoint clips and the final video use the corresponding segments of the original master audio.
- No intermediate `LoadVideo`, latent Save/Load chain, or disk reload is used.

## Files

| File | Purpose |
|---|---|
| `MiniMax_H3_6clip_direct_workflow.json` | ComfyUI UI workflow. Drag this file onto the canvas. |
| `MiniMax_H3_6clip_direct_API.json` | API-format graph for inspection and automated validation. |
| `build_workflow.py` | Rebuilds both JSON files from the included structural template. |
| `validate_workflow.py` | Validates graph integrity against a running ComfyUI `/object_info` endpoint. |
| `templates/node_layout_template.json` | Structural node template used by the builder. Not the workflow users should load. |
| `patches/motion-context-658ba11-frames-only-payload.patch` | One-line frames-only fix for the pinned Motion Context revision below. |

## Requirements

### Software

- A recent [ComfyUI](https://github.com/Comfy-Org/ComfyUI) release with native MiniMax H3 nodes and the following Core nodes:
  - `MiniMaxH3ReferenceToVideo`
  - `TrimAudioDuration`
  - `BatchImagesNode`
  - `CreateVideo`, `GetVideoComponents`, and `SaveVideo`
  - `PrimitiveStringMultiline` and `PrimitiveInt`
- NVIDIA CUDA is expected by the included `ClipProjLoader` settings.
- The workflow was prepared around a 12 GB RTX 4070 configuration. Start at 384×544 on other 12 GB cards. Higher resolution increases memory use and may fail.

### Required custom nodes

1. [ComfyUI-H3-Motion-Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context)
2. [ComfyUI-ClipProj](https://github.com/nicolab28/ComfyUI-ClipProj) 0.1.4 or newer

For a reproducible installation, stop ComfyUI and install the exact Motion Context revision validated with this workflow. Replace `/path/to/this-repository` with the directory containing this README:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context
git -C ComfyUI-H3-Motion-Context checkout --detach 658ba11ae91737391a247cf9758d0063c43491b3
git -C ComfyUI-H3-Motion-Context apply --check /path/to/this-repository/patches/motion-context-658ba11-frames-only-payload.patch
git -C ComfyUI-H3-Motion-Context apply /path/to/this-repository/patches/motion-context-658ba11-frames-only-payload.patch
git clone https://github.com/nicolab28/ComfyUI-ClipProj
```

Restart ComfyUI after installation. ComfyUI Manager may install a different Motion Context revision, so do not use its unpinned result when exact reproduction matters.

`ComfyUI-ClipProj` currently declares no extra pip dependencies. Do not install unrelated packages globally; use the Python environment belonging to your ComfyUI installation whenever a custom node explicitly requires Python packages.

### Critical frames-only Motion Context fix

This workflow is validated against upstream `ComfyUI-H3-Motion-Context` version `0.3.0`, commit [`658ba11ae91737391a247cf9758d0063c43491b3`](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context/commit/658ba11ae91737391a247cf9758d0063c43491b3) (2026-08-12). At that exact revision the fix is **not** present: `_ensure_payload_patch()` is still called only when `context_latent` or `context_audio` is supplied. This frames-only workflow supplies neither, so the included revision-specific patch is required.

After patching, the beginning of `MiniMaxH3MotionContext.apply()` executes both initializers unconditionally:

```python
_ensure_layout_patch()
_ensure_payload_patch()
```

They must run before the video/context payload is assembled. Calling `_ensure_payload_patch()` only on a latent/audio path can produce an 8× shape mismatch such as `468 vs 3744` or `204 vs 1632`.

| Reproducibility item | Value |
|---|---|
| Validated upstream version | `0.3.0` |
| Validated upstream commit | [`658ba11ae91737391a247cf9758d0063c43491b3`](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context/commit/658ba11ae91737391a247cf9758d0063c43491b3) |
| Patch file | `patches/motion-context-658ba11-frames-only-payload.patch` |
| Upstream `nodes.py` SHA-256 (LF) | `A55A99AEB9C223E33E7ADF2F6AE456726903DB07E61E08418AA7E62EA9D9CC97` |
| Patched `nodes.py` SHA-256 (LF) | `4C6B813FAB8BF76614C1B88B53F862621D125AF3A6DB329C716410A12E7133ED` |

The included patch was checked against that exact commit with `git apply --check` and the patched file passed `python -m py_compile`.

If Motion Context is updated later, choose one of these paths:

1. For exact reproduction, continue using the pinned commit and included patch.
2. To test a newer revision, first inspect `MiniMaxH3MotionContext.apply()`. If both calls are already unconditional near the start of `apply()`, do **not** apply this patch.
3. If a newer revision still lacks the fix, port the one-line change to that revision and test it separately. Do not blindly apply or copy the revision-specific `nodes.py` over newer code.

## Models

This repository does not include model weights. Download weights only from sources whose licenses you accept.

| Role | Filename used by the workflow | ComfyUI directory | Suggested source |
|---|---|---|---|
| MiniMax H3 Ref2VA diffusion model | `minimax_h3_ref2va_pruned_w4a8_mixed.safetensors` | `models/diffusion_models/` | A compatible MiniMax H3 Ref2VA build; the official base repository is [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3). If your build uses another filename, select it in the UNET Loader. |
| Video VAE | `minimax_h3_video_vae_fp16.safetensors` | `models/vae/` | [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3) |
| Audio VAE | `minimax_h3_audio_vae_fp32.safetensors` | `models/vae/` | [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3) |
| Qwen3-VL 4B text encoder | `qwen3vl_4b_fp8_scaled.safetensors` | `models/text_encoders/` | [Comfy-Org/Krea-2](https://huggingface.co/Comfy-Org/Krea-2) |
| ClipProj matrix | `h3_qwen3vl_4b_tap24.safetensors` | `models/clip_projections/` | [NicoLab28/ClipProj-MiniMax-H3](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3) |

The included projection filename is a legacy name retained in the ClipProj model repository under `obsolete/`. New ClipProj releases use `mmh3-...-ClipProj...` names. For exact reproduction, use the named legacy matrix. To use a current 4B matrix, choose a compatible 4B projection in `ClipProjLoader` after loading the workflow and test the result before a long render.

ComfyUI installations using `extra_model_paths.yaml` may store these files elsewhere; the essential requirement is that the corresponding loader can see them.

## Installation and first run

1. Update ComfyUI and install the two required custom nodes.
2. Confirm the frames-only Motion Context fix described above.
3. Put the required model files in their ComfyUI model directories.
4. Start ComfyUI on the intended GPU.
5. Drag `MiniMax_H3_6clip_direct_workflow.json` onto the ComfyUI canvas.
6. Resolve any red or missing nodes before queuing.
7. In `REFERENCE IMAGE - change here`, upload or select the reference image.
8. In `MASTER AUDIO - change here`, upload or select a master audio file at least `719 / 24 = 29.9583` seconds long.
9. Edit `PROMPT - shared by all 6 clips`.
10. Set `WIDTH - shared` and `HEIGHT - shared`. Both must be positive multiples of 16.
11. Check model selections and the `ClipProjLoader` device.
12. Queue once.

The default generation settings are:

| Setting | Value |
|---|---:|
| Resolution | 384×544 |
| Frame rate | 24 fps |
| Steps | 20 |
| Sampler | `res_multistep` |
| Scheduler | `simple` |
| Denoise | 1.0 |
| Clip 1 generation | 124 frames |
| Clip 2–6 generation | 141 frames each |
| Motion Context | 22 video frames |
| Final output | 719 frames / 29.9583 s |

### Reference generation time

The following is one measured result from the original development PC. It is a reference value, not a guaranteed benchmark.

| Item | Measured environment |
|---|---|
| GPU used by ComfyUI | NVIDIA GeForce RTX 4070, 12 GB (physical GPU 0) |
| CPU | Intel Core i3-12100F |
| System RAM | 48 GB |
| NVIDIA driver | 591.86 |
| Workflow | Fixed 6 clips; clip 1 = 124f, clips 2–6 = 141f then trim 22f |
| Video settings | 384×544, 24 fps, 20 steps, `res_multistep` / `simple`, denoise 1.0 |
| Final video | 719 frames, approximately 29.958 seconds |
| Total Queue execution time | **12 minutes 33 seconds** (`Prompt executed in 00:12:33`) |

The reported total is the elapsed time for the complete one-Queue workflow, including all six H3 generations, Motion Context trimming, checkpoint clip saves, final concatenation, and final video save. One sampler shown near the end of the same log took approximately 1 minute 50 seconds for 20 steps; this is not the total. The later Real-ESRGAN upscale is also not included. Actual time varies with GPU, VRAM behavior, model/cache state, resolution, ComfyUI/custom-node revisions, storage, and other GPU load.

### GPU selection

The `ClipProjLoader` is set to `cuda:0`. This is the logical CUDA device visible to the ComfyUI process. On a multi-GPU system, start ComfyUI with the intended physical GPU exposed, then verify the device shown by ComfyUI. Do not use persistent system-wide CUDA environment changes merely for this workflow.

## Timeline and audio ranges

Frame ranges below are zero-based, with an exclusive end.

| Clip | Visible master range | Ref2VA master range | Generated | Trimmed | Delivered |
|---:|---:|---:|---:|---:|---:|
| 1 | `[0,124)` | `[0,124)` | 124f | 0f | 124f |
| 2 | `[124,243)` | `[102,243)` | 141f | 22f | 119f |
| 3 | `[243,362)` | `[221,362)` | 141f | 22f | 119f |
| 4 | `[362,481)` | `[340,481)` | 141f | 22f | 119f |
| 5 | `[481,600)` | `[459,600)` | 141f | 22f | 119f |
| 6 | `[600,719)` | `[578,719)` | 141f | 22f | 119f |

The Ref2VA audio windows for neighboring continuation clips overlap by 22 frames. After generation, Motion Context Trim removes the generated leading 22-frame context from clips 2–6. The final visible sequence is `124 + 5 × 119 = 719` frames.

## Outputs and checkpoints

Each clip is saved before the next clip begins:

```text
ComfyUI/output/MiniMax-H3-6clip/clips/clip01_*.mp4
ComfyUI/output/MiniMax-H3-6clip/clips/clip02_*.mp4
...
ComfyUI/output/MiniMax-H3-6clip/clips/clip06_*.mp4
```

The final joined video is saved under:

```text
ComfyUI/output/MiniMax-H3-6clip/final_719f_*.mp4
```

Checkpoint MP4s contain the visible master-audio segment for that clip, not H3-generated audio. If a later clip fails, previously saved MP4s remain. The current workflow does **not** automatically resume from those MP4s; they are recovery assets and diagnostics.

## How the checkpoint chain works

```text
generate clip N
  -> trim 22 context frames when N > 1
  -> CreateVideo with visible original-master audio
  -> SaveVideo checkpoint
  -> GetVideoComponents from the returned VIDEO object
  -> pass IMAGE directly to clip N+1 context_frames
```

`SaveVideo` is part of the dependency path. Clip N+1 therefore cannot begin before clip N's checkpoint save completes. `GetVideoComponents` reads the VIDEO object returned by `SaveVideo`; it does not load the MP4 back from disk.

## Troubleshooting

### Missing custom nodes

Update ComfyUI, install the two required custom-node repositories, restart ComfyUI, and reload the workflow. Do not install arbitrary node packs just to clear unrelated warnings.

### 8× shape mismatch

If an error contains values such as `468 vs 3744` or `204 vs 1632`, verify that `_ensure_layout_patch()` and `_ensure_payload_patch()` are called unconditionally at the start of `MiniMaxH3MotionContext.apply()`.

### Model not found

Confirm the filename and model directory. If you use a differently named compatible model, select it manually in the corresponding loader after importing the workflow.

### Audio trim error

The master audio must be at least 29.9583 seconds. Core `Trim Audio Duration` raises an error if a requested interval lies outside the audio.

### CUDA out of memory

- Start at 384×544.
- Close other GPU workloads.
- Confirm ClipProj uses the intended GPU and `resident` mode.
- Do not increase width or height until one complete six-clip render succeeds.
- A partially completed run should leave earlier checkpoint MP4s in the output directory.

### The image or audio did not change

Change the values in the shared `Load Image` and `Load Audio` nodes, then queue a new run. Editing a JSON file on disk does not modify a workflow already open in the ComfyUI browser; reload the workflow when necessary.

## Known limitations

- **Known lip-sync issue:** the performer may continue lip movements during instrumental or other no-lyric sections. This has been observed even though the supplied prompt explicitly asks for relaxed, mostly closed lips when no vocal is present. The workflow currently has no automatic vocal-activity mask or correction step, and replacing H3 audio with the master audio does not correct the generated mouth motion. Inspect instrumental sections in every completed clip; affected shots may require regeneration, prompt adjustment, or separate post-processing.
- Exactly six clips; no loop or dynamic clip count.
- One shared prompt and resolution for all clips.
- One Queue execution can take a long time.
- No automatic resume after a failed clip.
- Unlike the earlier script pipeline, this graph performs no waveform-correlation QA gate between clips.
- Checkpoint files protect completed clips, but changing an early clip requires regenerating the downstream chain.
- The workflow intentionally discards H3-generated audio in favor of the original master audio.

## Rebuilding and validation

Rebuild the UI and API JSON files:

```bash
python build_workflow.py
```

With ComfyUI running at `http://127.0.0.1:8188`, validate the graph and installed node classes:

```bash
python validate_workflow.py
```

The validator does not queue a render. It checks graph integrity, node availability, clip/audio ranges, frames-only Motion Context wiring, checkpoint dependencies, and the final 719-frame assembly.

---

# 日本語

このリポジトリは、MiniMax H3 Ref2VAで固定6クリップを1回のQueueで直列生成するComfyUI workflowです。前クリップ末尾22フレームを次クリップの映像Motion Contextへ渡し、完成した各クリップをチェックポイントMP4として保存してから次へ進みます。最後に全visibleフレームを結合し、H3生成音声を使わずoriginal master音源を付けた719フレームの完成動画を保存します。

1枚の参照画像と1つのmaster音源を使う約30秒のパフォーマンス動画を想定しています。clip間はメモリ上のIMAGEで接続し、保存したMP4をディスクから再読込しません。

> 状態：91ノード、185リンク、音声区間、Motion Context接続、チェックポイント依存関係、719フレーム出力を検証済みです。ただしモデル構成、ComfyUI、VRAM、カスタムノードのバージョン差があるため、新しい環境での初回フル生成は互換性テストとして扱ってください。

## 特徴

- Queueを1回押すだけで6クリップを順番に生成します。
- 参照画像、master音源、プロンプト、幅、高さは全クリップ共通です。
- clip01は124フレーム生成します。
- clip02～06は映像のみ22フレームのMotion Contextを使って141フレーム生成し、先頭22フレームを削除して119 visibleフレームにします。
- 継続クリップのRef2VA音声には、original master音源から直前22フレーム分の重複区間を含めます。
- `context_latent`、`context_audio`、Motion Context側の`audio_vae`は意図的に未接続です。
- 各visibleクリップは、次クリップ開始前に必ずMP4保存されます。
- `124 + 119 × 5 = 719`フレームを24fpsで結合し、約29.958秒にします。
- H3生成音声はデコードしません。各チェックポイントと完成動画にはoriginal master音源の対応区間を使用します。
- 中間`LoadVideo`、latent Save/Load chain、チェックポイントMP4のディスク再読込は使用しません。

## ファイル構成

| ファイル | 用途 |
|---|---|
| `MiniMax_H3_6clip_direct_workflow.json` | ComfyUI用UI workflow。これをキャンバスへドラッグ＆ドロップします。 |
| `MiniMax_H3_6clip_direct_API.json` | 検査・自動検証用API形式graphです。 |
| `build_workflow.py` | 同梱テンプレートから2つのJSONを再生成します。 |
| `validate_workflow.py` | 起動中ComfyUIの`/object_info`と照合してgraphを検証します。 |
| `templates/node_layout_template.json` | builder用の構造テンプレートです。ユーザーが読み込むworkflowではありません。 |
| `patches/motion-context-658ba11-frames-only-payload.patch` | 下記の固定Motion Context revision専用のframes-only修正です。 |

## 必要環境

### ソフトウェア

- MiniMax H3と以下のCoreノードに対応した新しい[ComfyUI](https://github.com/Comfy-Org/ComfyUI)
  - `MiniMaxH3ReferenceToVideo`
  - `TrimAudioDuration`
  - `BatchImagesNode`
  - `CreateVideo`、`GetVideoComponents`、`SaveVideo`
  - `PrimitiveStringMultiline`、`PrimitiveInt`
- 同梱workflowの`ClipProjLoader`設定はNVIDIA CUDAを前提としています。
- RTX 4070 12GB向け構成を基準に作成しています。他の12GB GPUでは384×544から開始してください。高解像度ほどメモリ使用量が増え、失敗する可能性があります。

### 必須カスタムノード

1. [ComfyUI-H3-Motion-Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context)
2. [ComfyUI-ClipProj](https://github.com/nicolab28/ComfyUI-ClipProj) 0.1.4以降

再現性を確保する場合はComfyUIを停止し、このworkflowで検証したMotion Contextのrevisionを固定して導入します。`/path/to/this-repository`は、このREADMEがあるフォルダの実際のパスへ置き換えてください。

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context
git -C ComfyUI-H3-Motion-Context checkout --detach 658ba11ae91737391a247cf9758d0063c43491b3
git -C ComfyUI-H3-Motion-Context apply --check /path/to/this-repository/patches/motion-context-658ba11-frames-only-payload.patch
git -C ComfyUI-H3-Motion-Context apply /path/to/this-repository/patches/motion-context-658ba11-frames-only-payload.patch
git clone https://github.com/nicolab28/ComfyUI-ClipProj
```

導入後はComfyUIを再起動してください。ComfyUI Managerでは別revisionが導入される可能性があるため、完全再現が必要な場合はManagerの未固定状態を使わないでください。

現在の`ComfyUI-ClipProj`には追加pip依存関係がありません。無関係なパッケージをグローバルPythonへ入れないでください。カスタムノードがPythonパッケージを明示的に要求する場合も、使用中ComfyUIに属するPython環境へ導入します。

### frames-only Motion Contextの重要修正

このworkflowはupstream `ComfyUI-H3-Motion-Context` version `0.3.0`、commit [`658ba11ae91737391a247cf9758d0063c43491b3`](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context/commit/658ba11ae91737391a247cf9758d0063c43491b3)（2026-08-12）で検証しています。このrevisionには修正がまだありません。`_ensure_payload_patch()`は`context_latent`または`context_audio`がある場合にしか呼ばれません。このframes-only workflowはどちらも渡さないため、同梱のrevision専用patchが必要です。

patch適用後は、`MiniMaxH3MotionContext.apply()`冒頭で次の2つが無条件に実行されます。

```python
_ensure_layout_patch()
_ensure_payload_patch()
```

映像/context payloadを組み立てる前に呼び出されている必要があります。`_ensure_payload_patch()`がlatent/audio経路だけから呼ばれる場合、`468 vs 3744`や`204 vs 1632`のような8倍shape mismatchが発生することがあります。

| 再現性項目 | 値 |
|---|---|
| 検証済みupstream version | `0.3.0` |
| 検証済みupstream commit | [`658ba11ae91737391a247cf9758d0063c43491b3`](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context/commit/658ba11ae91737391a247cf9758d0063c43491b3) |
| patchファイル | `patches/motion-context-658ba11-frames-only-payload.patch` |
| upstream `nodes.py` SHA-256（LF） | `A55A99AEB9C223E33E7ADF2F6AE456726903DB07E61E08418AA7E62EA9D9CC97` |
| patch適用後`nodes.py` SHA-256（LF） | `4C6B813FAB8BF76614C1B88B53F862621D125AF3A6DB329C716410A12E7133ED` |

同梱patchはこのcommitに対して`git apply --check`済みで、適用後ファイルは`python -m py_compile`に合格しています。

今後Motion Contextが更新された場合は、次のように扱ってください。

1. 完全再現を優先する場合は、固定commitと同梱patchを引き続き使います。
2. 新revisionを試す場合は、最初に`MiniMaxH3MotionContext.apply()`を確認します。冒頭で2つの呼出しがすでに無条件なら、このpatchは適用しません。
3. 新revisionでも未修正なら、そのrevisionへ1行修正を移植し、別途検証します。revision専用patchや古い`nodes.py`を新しいコードへ安易に適用・上書きしません。

## モデル

このリポジトリにはモデルweightを含めません。各配布元のライセンスを確認してダウンロードしてください。

| 役割 | workflow既定ファイル名 | ComfyUI配置先 | 配布元候補 |
|---|---|---|---|
| MiniMax H3 Ref2VA diffusion model | `minimax_h3_ref2va_pruned_w4a8_mixed.safetensors` | `models/diffusion_models/` | 互換性のあるMiniMax H3 Ref2VA build。公式baseは[Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3)。別名のbuildを使う場合はUNET Loaderで選択します。 |
| Video VAE | `minimax_h3_video_vae_fp16.safetensors` | `models/vae/` | [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3) |
| Audio VAE | `minimax_h3_audio_vae_fp32.safetensors` | `models/vae/` | [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3) |
| Qwen3-VL 4B text encoder | `qwen3vl_4b_fp8_scaled.safetensors` | `models/text_encoders/` | [Comfy-Org/Krea-2](https://huggingface.co/Comfy-Org/Krea-2) |
| ClipProj matrix | `h3_qwen3vl_4b_tap24.safetensors` | `models/clip_projections/` | [NicoLab28/ClipProj-MiniMax-H3](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3) |

同梱workflowのprojection名は、ClipProjモデルリポジトリの`obsolete/`に残されている旧名です。完全に同じ構成を再現する場合は、この旧matrixを使用します。現在の`mmh3-...-ClipProj...`形式の4B matrixを使う場合は、workflow読込後に`ClipProjLoader`で互換4B matrixを選択し、長時間生成前に結果を確認してください。

`extra_model_paths.yaml`を使うComfyUIでは別の場所へ配置できます。対応するloaderからファイルが見えることが重要です。

## 導入と初回実行

1. ComfyUIを更新し、必須カスタムノード2つを導入します。
2. 上記frames-only Motion Context修正を確認します。
3. 必要モデルをComfyUIの各モデルフォルダへ配置します。
4. 使用するGPUを指定してComfyUIを起動します。
5. `MiniMax_H3_6clip_direct_workflow.json`をComfyUIキャンバスへドラッグ＆ドロップします。
6. 赤色またはMissing表示のノードをすべて解消します。
7. `REFERENCE IMAGE - change here`で参照画像をアップロードまたは選択します。
8. `MASTER AUDIO - change here`で`719 / 24 = 29.9583`秒以上のmaster音源をアップロードまたは選択します。
9. `PROMPT - shared by all 6 clips`を編集します。
10. `WIDTH - shared`と`HEIGHT - shared`を設定します。両方とも正の16の倍数にします。
11. モデル選択と`ClipProjLoader`のdeviceを確認します。
12. Queueを1回実行します。

既定生成設定：

| 設定 | 値 |
|---|---:|
| 解像度 | 384×544 |
| フレームレート | 24fps |
| Steps | 20 |
| Sampler | `res_multistep` |
| Scheduler | `simple` |
| Denoise | 1.0 |
| clip01生成長 | 124フレーム |
| clip02～06生成長 | 各141フレーム |
| Motion Context | 映像22フレーム |
| 完成動画 | 719フレーム／29.9583秒 |

### 生成時間の参考値

以下は、このworkflowを作成したPCでの実測例です。性能を保証するベンチマーク値ではなく、所要時間の目安です。

| 項目 | 実測環境 |
|---|---|
| ComfyUIで使用したGPU | NVIDIA GeForce RTX 4070、12GB（物理GPU 0） |
| CPU | Intel Core i3-12100F |
| システムRAM | 48GB |
| NVIDIA driver | 591.86 |
| workflow | 6clip固定、clip01は124f、clip02～06は141f生成後に22f Trim |
| 動画生成設定 | 384×544、24fps、20 steps、`res_multistep` / `simple`、denoise 1.0 |
| 完成動画 | 719フレーム、約29.958秒 |
| Queue全体の実行時間 | **12分33秒**（`Prompt executed in 00:12:33`） |

この合計時間は、Queueを1回実行してから、6本すべてのH3生成、Motion Context Trim、各clipのチェックポイント保存、最終結合、完成動画保存までを含む実測時間です。同じログ末尾付近に表示された20 stepsのSampler処理約1分50秒は最後の個別生成処理であり、全体時間ではありません。後から実行したReal-ESRGANアップスケール時間も含みません。実際の時間はGPU、VRAMの動作、model/cache状態、解像度、ComfyUI・カスタムノードのrevision、ストレージ、他のGPU負荷により変動します。

### GPU指定

`ClipProjLoader`は`cuda:0`に設定されています。これはComfyUIプロセスから見える論理CUDA deviceです。複数GPU環境では、目的の物理GPUをComfyUIプロセスへ公開して起動し、ComfyUIが表示するdeviceを確認してください。このworkflowだけのために永続的なシステム全体のCUDA環境変数変更を行う必要はありません。

## タイムラインと音声区間

以下は0始まり、終了位置を含まないフレーム範囲です。

| Clip | visible master区間 | Ref2VA master区間 | 生成 | Trim | 完成 |
|---:|---:|---:|---:|---:|---:|
| 1 | `[0,124)` | `[0,124)` | 124f | 0f | 124f |
| 2 | `[124,243)` | `[102,243)` | 141f | 22f | 119f |
| 3 | `[243,362)` | `[221,362)` | 141f | 22f | 119f |
| 4 | `[362,481)` | `[340,481)` | 141f | 22f | 119f |
| 5 | `[481,600)` | `[459,600)` | 141f | 22f | 119f |
| 6 | `[600,719)` | `[578,719)` | 141f | 22f | 119f |

隣接する継続クリップのRef2VA用音声は22フレーム重複します。生成後にMotion Context Trimがclip02～06の先頭22フレームを削除します。完成visible映像は`124 + 119 × 5 = 719`フレームです。

## 出力とチェックポイント

各クリップは次クリップ開始前に保存されます。

```text
ComfyUI/output/MiniMax-H3-6clip/clips/clip01_*.mp4
ComfyUI/output/MiniMax-H3-6clip/clips/clip02_*.mp4
...
ComfyUI/output/MiniMax-H3-6clip/clips/clip06_*.mp4
```

最終結合動画：

```text
ComfyUI/output/MiniMax-H3-6clip/final_719f_*.mp4
```

チェックポイントMP4にはH3生成音声ではなく、そのclipのvisible master音源区間が入ります。後続clipで失敗しても、それ以前のMP4は残ります。現状のworkflowは、保存されたMP4からの自動再開には対応していません。チェックポイントは復旧素材と診断用です。

## チェックポイント連鎖の仕組み

```text
clip N生成
  -> N > 1ならcontext 22フレームをTrim
  -> visible original-master音声でCreateVideo
  -> SaveVideoでチェックポイント保存
  -> 返されたVIDEO objectをGetVideoComponentsへ入力
  -> IMAGEをclip N+1のcontext_framesへ直接渡す
```

`SaveVideo`自体が依存経路に入っているため、clip Nの保存が終わる前にclip N+1は始まりません。`GetVideoComponents`は`SaveVideo`から返されたVIDEO objectを使用し、MP4をディスクからLoadし直しません。

## トラブルシューティング

### Missing custom nodes

ComfyUIを更新し、必須カスタムノード2つを導入して再起動後、workflowを読み直してください。無関係な警告を消すためだけに任意のnode packを追加しないでください。

### 8倍shape mismatch

`468 vs 3744`や`204 vs 1632`のような値を含む場合、`MiniMaxH3MotionContext.apply()`冒頭で`_ensure_layout_patch()`と`_ensure_payload_patch()`が無条件に呼ばれているか確認します。

### Model not found

ファイル名とモデル配置先を確認します。別名の互換モデルを使う場合は、workflow読込後に対応loaderで手動選択してください。

### Audio trim error

master音源は29.9583秒以上必要です。Coreの`Trim Audio Duration`は、要求区間が音源範囲外の場合にエラーになります。

### CUDA out of memory

- 384×544から始めます。
- 他のGPU workloadを終了します。
- ClipProjが目的GPUかつ`resident` modeになっているか確認します。
- 6clip完走を確認するまで解像度を上げないでください。
- 途中失敗時は、完了済みチェックポイントMP4が出力フォルダに残っているか確認します。

### 画像・音声を変えたのに反映されない

共通`Load Image`と`Load Audio`ノードを変更してから新しくQueueします。ディスク上のJSONを編集しても、ブラウザで既に開いているworkflowは自動更新されません。必要に応じてworkflowを読み直してください。

## 既知の制限

- **申し送り事項・口パクの既知問題：** 歌詞や歌声がない伴奏区間でも、演者が口パクを続けてしまう場合があります。現在のプロンプトには、非ボーカル区間では唇をリラックスさせ、ほぼ閉じた状態にする指示がありますが、それでも発生することを確認しています。このworkflowにはボーカル区間を自動判定するmaskや口の動きを修正する処理はなく、H3生成音声をoriginal master音源へ差し替えても映像内の口の動きは直りません。完成した各clipの伴奏区間を目視確認し、発生時は再生成、プロンプト調整、または別途後処理が必要です。
- 6クリップ固定で、loopや可変clip数はありません。
- 全クリップで共通プロンプト・共通解像度です。
- 1回のQueue完了まで長時間かかります。
- 失敗したclipからの自動再開はありません。
- 以前のscript版にあったclip間の波形相関QA gateはありません。
- 完成クリップは保存されますが、前半clipを変更した場合は後続chainも再生成が必要です。
- H3生成音声は意図的に破棄し、original master音源を使用します。

## 再生成と検証

UI/API JSONを再生成：

```bash
python build_workflow.py
```

ComfyUIを`http://127.0.0.1:8188`で起動した状態で検証：

```bash
python validate_workflow.py
```

validatorは動画生成をQueueしません。graphの整合性、ノード存在、clip/audio区間、frames-only Motion Context接続、チェックポイント依存関係、最終719フレーム結合を検査します。
