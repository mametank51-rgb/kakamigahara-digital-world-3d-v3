# 上戸町二丁目のデータ調査と加工記録

2026-12-14に初回調査、2026-12-15 JSTに入力を再展開・再取得。採用元は無料。未確認の撮影日、測量精度、料金、容量は不明と扱う。転用の際は各権利者の条件を保持する。

|資料|範囲・属性・時期・容量|取り扱い|
|---|---|---|
|[国土地理院 全国最新写真（シームレス）](https://maps.gsi.go.jp/development/ichiran.html#seamlessphoto)|z18、X230717–230727、Y103488–103497、旧版110枚、結合2816×2560、WebP約2.1MiB。中心換算0.487m/画素。撮影日・原解像度・位置精度不明|[利用規約](https://www.gsi.go.jp/kikakuchousei/kikakuchousei40182.html)・[申請要否](https://www.gsi.go.jp/common/000223838.pdf)の空中写真区分に基づき出典と加工を明示。写真を再投影せず結合し色・輪郭抽出、WebP化。標準地図や基盤地図等は未収録|
|[総務省統計局 e-Stat](https://www.e-stat.go.jp/gis/statmap-search/data?dlserveyId=A002005212020&code=21213&coordSys=1&format=shape&downloadType=5)|令和2年国勢調査、各務原市、約260KiB ZIP、JGD2000経緯度、二丁目 21213216002|[規約](https://www.e-stat.go.jp/terms-of-use)に従い出典と加工を表示。[境界注意事項](https://www.e-stat.go.jp/pdf/gis/notes/00200521.pdf)。法的町界や筆界ではない|
|[V1データ](https://github.com/mametank51-rgb/kakamigahara-digital-world-3d)|OSM中部 2026-12-13T21:20:59Z、Microsoft Japan 133002030、Mapzen USGS。高さ25m格子。V1配布ZIP約18MB|V1入力元URLとハッシュは DATA_PROVENANCE.json。旧版の比較用建物と広域標高を継承。元の推定高さは破棄。ODbL、CDLA、標高出典は ATTRIBUTION.md。派生DBを無償提供|
|[県3次元地形](https://gifu-opendata.pref.gifu.lg.jp/dataset/c11519-005)・[県案内](https://www.pref.gifu.lg.jp/page/449150.html)・[GIS](https://gis-gifu.jp/gifu/Map?mid=7)|森林・山地中心。案内上0.5m格子、オリジナルTXTは平均約900MB、最大約5GB規模。上戸町該当図郭の有効点・測量年度・密度・全域網羅は未確認|目録と個別の非営利条件、公共測量成果の複製・使用承認を別に扱う。未収録とは断定しない。点群をダウンロード・再配布していない|
|[第10回都市計画基礎調査](https://gifu-opendata.pref.gifu.lg.jp/dataset/c11654-089)|令和4年度、各務原市、建物用途・面積等。確認したC04は地域別集計|[県利用条件](https://www.pref.gifu.lg.jp/page/75247.html)と同梱注意事項を確認。個別住宅と対応できず建物属性への配賦・再配布なし|
|[PLATEAU](https://www.mlit.go.jp/plateau/open-data/)・[国土数値情報](https://nlftp.mlit.go.jp/ksj/)・[基盤地図](https://www.gsi.go.jp/kiban/)|各務原市の使用可能な詳細3Dは確認できず。地図外周線・ダウンロード版標高は未収録|利用手続と精度が確認できる範囲に限定。旧写真、地上画像、DSM・DTM対、農地筆ポリゴン、実測水路も未採用。Google系素材不使用|

GSI は国土地理院、MS は Microsoft、OSM は OpenStreetMap。元データの時点差、投影誤差、航空写真の倒れ込み、樹木遮蔽、影、白飛びがある。モデルは現況の住所・敷地・居住情報を表さない。

## V3 の採否と処理（2026-12-15 JST）

- [V2](https://github.com/mametank51-rgb/kakamigahara-digital-world-3d-v2) の結合元から x=230717…230721、y=103490…103494 と交差する900×890画素だけを切り出し。XYZ Web Mercator、338780バイト WebP。z19の461439/206984、z20の922878/413970等は404で高解像度化できず。[原画像サービス](https://service.gsi.go.jp/map-photos/app/help)のスキャン解像度だけでは地上分解能が決まらない。許諾・標定・重複のそろう原画像組を確保できず。AI補間なし。
- [地理院タイル](https://maps.gsi.go.jp/development/ichiran.html) DEM1A、1mメッシュ由来の標高PNG、XYZ z17 X115358…115360 Y51745…51747、各256角。撮影・測量年月と独立した標高精度不明。[申請要否](https://www.gsi.go.jp/common/000223838.pdf)のリアルタイム読込区分を使用。任意操作で提供元から直接読み込み、出典リンク付きで補間表示。オフライン再配布しない。建物を含むDSMではない。
- e-Statの市全域SHPを再取得しV2入力と一致を確認。県C04 ZIP約1.4MiBの二丁目の面積値は91,857.582m²、用途集計の合計は73。集計単位、撮影年、附属屋根の扱いが異なり得るため抽出率の分母にできない。
- [G空間情報センター](https://www.geospatial.jp/)等を含め、対象区画で公開利用できる地上写真、原点群、個別棟の高さと対応する台帳を確保できなかった。県データのカタログ表記から個別成果の再配布可とは判断していない。欠測の各属性は不明。
