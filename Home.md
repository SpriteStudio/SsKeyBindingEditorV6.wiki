========================================================

# SsKeyBindingEditorV6 v1.1.0.0

  Copyright(C) Web Technology Corp. All rights reserved.

========================================================
![画像](https://github.com/SpriteStudio/PSDtoSS6/blob/master/gui/images/icon.png)

## <a name="summary">概要  
- SsKeyBindingEditorV6とは  
SpriteStudio Ver.6.x用のショートカットキーカスタマイズツールです。  
ショートカットキーのアサイン変更や、どのようなショートカットがあるのかを把握する事ができます。  
これらを使いやすいようにカスタマイズしていただく事で作業の効率化が期待できます。  
[SpriteStudio Ver.5用のSsKeyBindingEditorはこちらを参照してください。](https://github.com/SpriteStudio/SsKeyBindingEditor)  
  
  
- 免責事項  
    - 本ソフトウェアはベータ版であり、動作検証、評価を目的として配布しているため、何らかの不具合が含まれている可能性があることをご了承いただいた上で、ご利用いただきますようお願い致します。  
    - 不具合・ご要望につきましてはissueにご投稿をお願いいたします。   
    - 予期せぬ具合を含んでいる可能性がございます。事前にデータのバックアップを行った後、ご利用ください。   
    - 利用することで発生したユーザー様の損害については、ウェブテクノロジは一切の責任を負いません。ご容赦ください。

## <a name="acquisition">ダウンロード
[こちら](https://github.com/SpriteStudio/SsKeyBindingEditorV6/releases)からダウンロードして下さい。
  
### SsKeyBindingEditorV6　Ver.1.0.1 をご利用の方へ
Ver.1.1.0以前（Ver.1.0.1、Ver.1.0.0）のバージョンをインストールしている場合、以前のバージョンのアンインストールを行ってからVer.1.1.0をインストールしてください。

## <a name="behavior">動作を確認している環境  
- 対応しているSpriteStudioのバージョン  
    - Ver.6.2.2

- 動作を確認しているOSのバージョン  
    - Windows版	：Windows 10  
    - Mac版	：Sierra(10.12) High Sierra(10.13)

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

### <a href="https://github.com/SpriteStudio/SsKeyBindingEditorV6/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/SsKeyBindingEditorV6/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SsKeyBindingEditorV6/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SsKeyBindingEditorV6/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントにご記入ください。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 別のプレイヤー、別のツールの質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">それぞれのページ</a>へ投稿してください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/SsKeyBindingEditorV6/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `SpriteStudioTechSupport@webtech.co.jp` に添付して送付してください。  
 - <a href="mailto:SpriteStudioTechSupport@webtech.co.jp?subject=[SsKeyBindingEditorV6]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

========================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

========================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。