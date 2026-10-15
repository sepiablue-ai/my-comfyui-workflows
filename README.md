# My ComfyUI Workflows — MiniMax H3 30-second videos on 12GB VRAM

**日本語:** VRAM 12GB（RTX 4070）で、MiniMax H3の約30秒の動画を作るComfyUIワークフロー集です。6本のclipをつなぐ方式は、384×544・719フレーム（約30秒）の完成動画まで、Queue 1回で12分33秒でした。

**English:** ComfyUI workflows for making about 30-second MiniMax H3 videos on a 12GB GPU (RTX 4070). The six-clip workflow produced a finished 384×544, 719-frame (about 30 s) video in 12 min 33 s from a single Queue click.

> 作者 / Author：かみもと（Kamimoto）｜検証速報 / Quick results：**[X（@sep_is_heim）](https://x.com/sep_is_heim)**｜解説記事 / Write-ups：**[note](https://note.com/sepiablue)**（[記事INDEX / Article index](https://note.com/sepiablue/n/n8e612c619a3e)）

## ワークフロー / Workflows

| フォルダ / Folder | 内容 / What it does | 実測 / Measured |
|---|---|---|
| [ComfyUI-MiniMax-H3-30s-SingleScene](ComfyUI-MiniMax-H3-30s-SingleScene/README.md) | 参照画像1枚と音源から、Ref2VAの6 clipを直前22フレームでつなぎ、約30秒の動画にする / Six Ref2VA clips chained with 22 frames of motion context into one ~30 s video from one reference image and master audio | 384×544、20 steps、719フレーム：12分33秒（RTX 4070 12GB） / 384×544, 20 steps, 719 frames: 12 min 33 s |
| [vram12g-30s-longvideo](vram12g-30s-longvideo/workflow.json) | 先頭画像1枚から719フレーム（約30秒）を1回で生成するFL2VAワークフロー。Turbo LoRAで4 step、低VRAM attentionとFFN分割を使用 / Single-pass FL2VA workflow generating 719 frames (~30 s) from one first frame, 4 steps with a Turbo LoRA, low-VRAM attention and FFN chunking | 576×832、[入力例](vram12g-30s-longvideo/input-sample.webp)と[出力例](vram12g-30s-longvideo/output-sample.mp4)を同梱 / sample input and output included |

各ワークフローは特定の環境で確認した実験的な構成です。詳細と必要なノード・モデルは各フォルダを参照してください。 / These are experimental setups verified in a specific environment. See each folder for details, required nodes and models.

## 作者・関連リポジトリ / Author and related repositories

**日本語:** かみもと（Kamimoto）です。RTX 4070 12GBで、MiniMax H3とComfyUIの高速化・省VRAM化を実測しながら公開しています。

**English:** I'm Kamimoto (かみもと). I measure and publish MiniMax H3 and ComfyUI speed-ups and VRAM reductions on an RTX 4070 12 GB.

- X：[@sep_is_heim](https://x.com/sep_is_heim) — 検証速報 / quick results with step counts, seconds and speed-ups
- note：[かみもと｜ローカルAI生成](https://note.com/sepiablue) — 解説記事 / write-ups in Japanese（[記事INDEX / Article index](https://note.com/sepiablue/n/n8e612c619a3e)）
- [さやかベンチマーク / Sayaka Benchmark](https://sayakabenchmark.pages.dev/) — H3ワークフローの速度・画質比較 / speed and quality comparison of H3 workflows

| リポジトリ / Repository | 内容 / What it does |
|---|---|
| [ComfyUI-H3-X2-Stream](https://github.com/sepiablue-ai/ComfyUI-H3-X2-Stream) | X2 VAEのINT8化と非同期NVENC保存。1088×1920の音声付き5秒動画を約60秒で生成 / INT8 X2 VAE and asynchronous NVENC saving; 5 s 1088×1920 video with audio in about 60 s |
| [ComfyUI-H3-LBH-X2-Stream](https://github.com/sepiablue-ai/ComfyUI-H3-LBH-X2-Stream) | 低解像度3step＋高解像度1step。14秒動画で約25%短縮 / 3 low-resolution steps + 1 high-resolution step; about 25% faster for 14 s video |
| [ComfyUI-H3-AudioFirst-X2-Stream](https://github.com/sepiablue-ai/ComfyUI-H3-AudioFirst-X2-Stream) | 音声を先に作って固定し、金属的な響きを抑える2パス生成 / Audio-first two-pass generation that reduces the metallic voice |
| [ComfyUI-MiniMax-H3-W4A4-VSA](https://github.com/sepiablue-ai/ComfyUI-MiniMax-H3-W4A4-VSA) | Ref2VAの高速化（FC1 W4A4、Streaming VSA） / Ref2VA acceleration with FC1 W4A4 and Streaming VSA |
