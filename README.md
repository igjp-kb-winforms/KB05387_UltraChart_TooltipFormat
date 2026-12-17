# UltraChart ツールチップのフォーマット

UltraChart のツールチップに表示する数値を、3 桁区切りにフォーマットするサンプルです。
`Tooltips.FormatString` プロパティに書式を指定すると、ツールチップの表示内容をカスタマイズできます。

## ポイント

- [Form1.cs](UltraChart_Format_Tooltip_ThousandSeparator/Form1.cs): `Form1_Load` で、`ultraChart1.Tooltips.FormatString` に `<DATA_VALUE:#,##0>` を指定しています。縦棒グラフ (`ColumnChart`) に、東京本社・名古屋支社・京都支社のデータを表示します。

詳しい解説は、KB 記事「[UltraChart ツールチップのフォーマット](https://kb.jp.infragistics.com/?p=5387)」を参照してください。

## 実行方法

Visual Studio でソリューション `UltraChart_Format_Tooltip_ThousandSeparator.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics Windows Forms の 20.2 (`Infragistics4.*.v20.2`) を参照します。Infragistics 製品のライセンスと、該当バージョンのアセンブリが必要です。
このサンプルは、作成時点の版のまま保存しています。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
