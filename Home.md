### CityGMLとは
"CityGML は、都市スケールの分析・シミュレーションに必要なセマンティクスを記述できる地理空間データのための唯一の標準データフォーマットである。諸外国では国家・都市レベルでのデータ整備が進められているが、日本における大規模なデータ整備は今回が初の試みである。

CityGML は、都市に存在する建物や街路、橋梁などのオブジェクトを地物として定義し、形状や名称、種類、建築年といったオブジェクトについての空間・時間・主題に係る全ての情報を地物の属性として定義している。この厳密性の高さにより、誰が作った3D都市モデルであっても、どの場所の3D都市モデルであっても、一貫性のあるデータ構造となる。"

from - https://www.mlit.go.jp/plateau/learning/

### 仕様
* [Project PLATEAU](https://www.mlit.go.jp/plateau/)
    * [3D都市モデル標準製品仕様書（第2.3版）](https://www.mlit.go.jp/plateau/file/libraries/doc/plateau_doc_0001_ver02.pdf)
    * [3D都市モデル標準製品仕様書（第2.3版）(HTML)](https://www.mlit.go.jp/plateaudocument/)
    * [3D都市モデル整備のためのBIM活用マニュアル（第1.0版）](https://www.mlit.go.jp/plateau/file/libraries/doc/plateau_doc_0003_ver01.pdf)
    * [3D都市モデルのデータ変換マニュアル](https://www.mlit.go.jp/plateau/file/libraries/doc/plateau_doc_0007_ver01.pdf)
        * [3D都市モデルのデータ変換マニュアル](https://github.com/Project-PLATEAU/Data-Conversion-Manual-for-3D-City-Model)
    * [G空間情報センター](https://www.geospatial.jp/ckan/dataset/plateau)
    * [GitHub](https://github.com/Project-PLATEAU)
* [i－都市再生技術仕様（案）／i-UR Technical Materials](https://www.chisou.go.jp/tiiki/toshisaisei/itoshisaisei/iur/index.html)
* [東京都デジタルツイン実現プロジェクト](https://info.tokyo-digitaltwin.metro.tokyo.lg.jp/)
    * [CityJSONに変換するcitygml-toolsの日本語マニュアル](https://github.com/tokyo-digitaltwin/citygml-tools)
* [国土交通データプラットフォーム](https://www.mlit-data.jp/platform/)
* [スマートシティ官民連携プラットフォーム](https://www.mlit.go.jp/scpf/)
* [CityGML](https://www.ogc.org/standards/citygml)
* [CityJSON](https://www.cityjson.org/)
* [FME](https://www.safe.com/fme/)

####　CityGMLの解説
* [CityGMLとCityJSONについての理解](https://tidacancan.medium.com/citygmlとcityjsonについて-アドベントカレンダー12月16日-84cde663c429)
* [20150224_CityGRID製品概略](http://www.infoserve.co.jp/doc/UVMSystems/20150224_CityGRID%90%BB%95i%8AT%97%AA.pdf)

### 変換ツール

#### Java
* [citygml-osm](https://github.com/yuuhayashi/citygml-osm)
    * [citygml-osm wiki](https://github.com/yuuhayashi/citygml-osm/wiki/Transformation)

#### C#
* [PlateauCityGml](https://github.com/ksasao/PlateauCityGmlSharp)

#### FME
* [『PLATEAU』の都市3Dデータ形式CityGMLをFBXに変換してUnityで遊ぶ ](https://tatsuya1970.com/?p=15666)
* [PLATEAUのCityGMLモデルを、FBXに変換する手順を世界一わかりやすく説明する](https://qiita.com/GaT39/items/9c69942200409c197de5)

### CityJSON (Java)
* citygml4j - The Open Source Java API for CityGML
    * [citygml4j / citygml-tools](https://github.com/citygml4j/citygml-tools)
    * [citygml4j /citygml4j](https://github.com/citygml4j/citygml4j)
* [Plateau の 3D データから建物を個別にメッシュとして取り出す](https://zenn.dev/kymok/articles/ef33a801527372)
