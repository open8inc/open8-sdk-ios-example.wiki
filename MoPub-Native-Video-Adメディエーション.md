# はじめに
本ドキュメントはOPEN8 Ad Platformの広告をMoPub Native Video Ad経由で配信する方法を解説します。

# 対応環境
iOS 8.0以上に対応しています。

# 必要環境
- Objective-C又はSwiftで開発されたiOS8.0以降対応のアプリ
- Xcode 8以降
- 株式会社オープンエイトより発行されたApp Key

# 導入の流れ
1. SDKをインストールします。
1. OPEN8 Adを初期化するコードをAppDelegate.mに追加します。
1. MoPubとのアダプターファイルを設置します。
1. UIViewのサブクラスを作り、広告のレイアウトを調整します。
