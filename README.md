# shikotan

## 自動セットアップ

Git と Python 3.10 以上を用意し、ターミナルで次の1行を実行してください。リポジトリの取得から依存関係・LLMアセットのセットアップまで行います。

Linux/macOS:

```bash
git clone https://github.com/BugDroi/shikotan.git && cd shikotan && bash installer/install.sh
```

Windows PowerShell:

```powershell
git clone https://github.com/BugDroi/shikotan.git; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; Set-Location shikotan; & .\installer\install.bat
```

セットアップで以下を自動的に行います。

- プロジェクト直下の `venv` を作成
- NVIDIA GPU があれば GPU 版を、なければ CPU 版を選択して PyTorch を導入
- Gradio、OpenCV、Pillow、NumPy、Matplotlib、OpenAIクライアント、OpenAI CLIPを導入
- 同梱済みの `llamafile` と Qwen GGUF を検出し、不足分だけをダウンロード

起動:

```bash
# terminal 1
./llamafile/run.sh

# terminal 2
source venv/bin/activate
python gradio-ui.py
```
