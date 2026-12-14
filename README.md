# AI Dance Studio
初期版：Tencent MimicMotion 1.1 を利用したダンス転写。Google ColabのGPUランタイムで実行する想定です。無料GPUの割当は保証されません。
## 起動
1. GitHubから Dance.ipynb をダウンロード。
2. https://colab.research.google.com/ でノートブックをアップロード。
3. ランタイムのタイプをGPUに変更し、上からセルを実行。
4. 最初は公式サンプルで確認し、次に自分の画像と動画を入力。
個人素材はGitHubにアップロードしないでください。利用許可のある素材のみ使用してください。
## 状態
初期実装。GPU上での動作は未検証。MimicMotionのみ実装。他モデル、RIFE、高画質化は未実装。品質検査は簡易的で、人物の同一性や砂嵐の完全検出は保証しません。
公式: https://github.com/Tencent/MimicMotion
