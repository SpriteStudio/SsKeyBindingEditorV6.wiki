========================================================

# SsKeyBindingEditorV6 v1.1.3.0

Copyright © CRI Middleware Co., Ltd.

========================================================

![画像](https://github.com/SpriteStudio/PSDtoSS6/blob/master/gui/images/icon.png)

## <a name="summary">概要  
- SsKeyBindingEditorV6とは  
SpriteStudio Ver.6.x用のショートカットキーカスタマイズツールです。  
ショートカットキーのアサイン変更や、どのようなショートカットがあるのかを把握する事ができます。  
これらを使いやすいようにカスタマイズしていただく事で作業の効率化が期待できます。  
[SpriteStudio Ver.5用のSsKeyBindingEditorはこちらを参照してください。](https://github.com/SpriteStudio/SsKeyBindingEditor)  
  
  
- 免責事項  
    - 本ソフトウェアはベータ版であり、動作検証、評価を目的として配布しております。
    - 予期せぬ不具合を含んでいる可能性がございます。事前にデータのバックアップを行った後、ご利用ください。  
    - 不具合・ご要望につきましてはissueにご投稿をお願いいたします。    
    - 利用することで発生したユーザー様の損害については、ウェブテクノロジは一切の責任を負いません。ご容赦ください。

## <a name="acquisition">ダウンロード
[こちら](https://github.com/SpriteStudio/SsKeyBindingEditorV6/releases)からダウンロードして下さい。
  
### SsKeyBindingEditorV6　Ver.1.0.1 をご利用の方へ
Ver.1.1.0以前（Ver.1.0.1、Ver.1.0.0）のバージョンをインストールしている場合、以前のバージョンのアンインストールを行ってからVer.1.1.0をインストールしてください。

## <a name="behavior">動作を確認している環境  
- 対応しているSpriteStudioのバージョン  
    - Ver.6.6.0

- 動作を確認しているOSのバージョン  
    - Windows版	：Windows 10  
    - Mac版	：Mojave(10.14), High Sierra(10.13), Sierra(10.12), 

## <a name="procedure">使い方  
[OPTPiX Help Center - SsKeyBindingEditorV6　ショートカットキーを編集](http://www.webtech.co.jp/help/ja/spritestudio/guide/tool/sskeybindingeditorv6/)を参照してください。  

## <a name="note">ご注意  
- **ショートカット設定ファイル（SsKeyBindings.xml）を作るため、一度 SpriteStudio Ver.6を起動する必要があります。**  
- ツールのフォルダにあるファイルを編集、削除しないでください。  
  SsStringTable.ja.dat、SsStringTable.en.datはツールの起動に必要なファイルです。編集、削除をしないでください。  
- キー単体の指定は「フレームコントロールウィンドウ」など、「～ウィンドウ」に属するコマンドに限られます。  
  例えば「編集」カテゴリにある「コピー」に”C”キー単体を、「元に戻す」に”Z"キー単体を割り当てるようなことはできません。  
  これらのコマンドには、Ctrl（Command） などの修飾キーを指定してください。  

### <a name="osshortcut">OS固有のショートカットキーとの重複について

OS固有のショートカットキーとSsKeyBindingEditorV6で設定したショートカットキーが重複した場合、OSの固有のショートカットキーが優先されることがあります。  
例えば　option + command + D　を設定すると　Dock の表示／非表示　操作を優先することがあります。  
意図しない動きをする場合、以下のページに該当するコマンドが無いかご確認いただき、ほかのショートカットキーを設定してください。  
- Windows  
  [https://www.microsoft.com/ja-jp/enable/products/keyboard/default.aspx?navIndex=4](https://www.microsoft.com/ja-jp/enable/products/keyboard/default.aspx?navIndex=4)
- Mac  
  [https://support.apple.com/ja-jp/HT201236](https://support.apple.com/ja-jp/HT201236)  

### macOS 固有の制限  
  - 修飾キーに option キー単体を指定した場合、fn キーを押しながら、もしくは、メインメニューを出した状態でないと動作しません。  
    - 「Shift＋Command＋キー」「Option＋Command＋キー」「Command＋キー」にて設定することをオススメします。   
  「Option＋Shift＋キー」では「Shift + option + d」は「option + D」となり fn キーの追加入力が必要となります。  
  - テンキー(Num xxxの割り当て)は非対応となります。設定は可能ですが操作できませんのでご注意ください。  

## <a name="inquiry">お問い合わせ

ご質問、ご要望、不具合のご報告は [Issues](../issues) に投稿してください。  
非公開でのお問い合わせを希望される場合は、[ヘルプセンター](https://www.webtech.co.jp/help/ja/spritestudio7/inquiries/ssplayer_tool/) よりお寄せください。  
再現データなどの送付が必要な場合も、上記ヘルプセンター経由でファイルを送信してください。

========================================================

株式会社ＣＲＩ・ミドルウェア    
​https://www.cri-mw.co.jp/    
Copyright © CRI Middleware Co., Ltd.

========================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。