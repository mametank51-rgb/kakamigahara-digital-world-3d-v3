# KAKAMIGAHARA DIGITAL WORLD 3D V3.0
### EXTREME PHOTOREALISM CHALLENGE　上戸町二丁目

[探索する](https://mametank51-rgb.github.io/kakamigahara-digital-world-3d-v3/) ・ [開発・精度報告と比較](REPORT.md) ・ [出典](DATA_SOURCES.md) ・ [利用条件](ATTRIBUTION.md) ・ [全ソースと試験](Source.zip)

![ブラウザ実描画](preview.jpg)

空中写真を基にした非公式の推定模型です。高さ・外観は未確認。写真比較では中央のスライダーを動かし、建物は屋根を選んでください。WASD移動、Q/E上下、ドラッグ旋回、地図で移動。タッチは方向パッドとピンチ。画質で道路沿いの歩行、推定意匠、標高、時刻を設定できます。地上写真比較は利用権のある手元の画像を一時表示し、視点は手動で合わせます。

## 公開と再構築

1. 配布物を展開し、index.htmlのある場所で `python -m http.server 8000` を実行。http://localhost:8000/ をWebGL 2対応ブラウザで開く。通常は同梱ファイルだけで動き、詳細地形を選んだときに地理院へ通信する。
2. 再公開する場合は出典とライセンスを保持して全ファイルをGitHubの専用公開リポジトリ直下に配置。Settings → Pages → Deploy from a branch → main → / (root) → Save。公開後はURL、写真比較、出典リンクを確認。[Pages制限](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)の公開1GB、月間100GB目安に注意。
3. 再構築する場合のみ公開ディレクトリをsite3とし、一つ上にSource.zipを展開してsrc3と並べる。index.htmlにCSSを内蔵。親で `npm install three@0.180.0 esbuild@0.28.2`、Python環境で `pip install numpy==2.3.5 shapely==2.2.0 opencv-python-headless==5.1.0.95 playwright`。src3内で `python fetch.py && python materials.py && python build.py && python evaluate.py && bash build.sh`。写真は提供元の規約に従い必要時のみ取得しキャッシュする。最新写真の更新で結果が変わり得る。試作を再現する場合は別コピーでbuild.pyに --pilot を付ける。
4. tests.pyとbench.pyはsrc3/chrome-headless-shell-linux64にChromeを用意。tests.pyのローカル標高応答は当時のタイルがある場合に限り使用。通常はq.context.routeの行を外して実通信で実行。demcheck.pyはローカルに同じ9枚がある場合の診断用。各ファイル名はdem1a_png-17-X-Y.png。

建物DBはbuildings.json、詳細形状はparts内のローカル頂点・面・方位、表示用の仮軒高eave、立上りrise。X東、Z南、Y上、単位m。scene.jsonに境界・面・道路・植生と同じ建物DB。base.jsonは同梱の広域地形。データ更新日時は日単位。出典詳細はDATA_PROVENANCE.json。国土地理院 空中写真加工・e-Stat加工・© OpenStreetMap contributors・Microsoft・Mapzen/USGS。
