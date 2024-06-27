# 応用空間情報学Ⅲ FOSS4Gツールの国際化 日本語翻訳作業ナレッジ

## このマニュアルの目的
このマニュアルでは、授業で行う[QGIS Desktopユーザーガイド/マニュアル(QGIS 3.28)](https://docs.qgis.org/3.28/ja/docs/user_manual/introduction/general_tools.html#layers-panel)の翻訳を[Transifex](https://www.transifex.com/)を使って行う方法について説明します。
詳しくはこの[QGIS翻訳マニュアル](https://www.qgis.org/ja/site/getinvolved/translate.html#becoming-translator)に書いてあります！一度目を通しておいてください。


## 作業手順概要
[QGIS](https://qgis.org/ja/site/)はオープンソースのGISソフトウェアで、多言語対応(Internationalization,通称i18n)を目指しています。今回使用するTransifexは翻訳管理プラットフォームで、多くのオープンソースプロジェクトで使用されています。


## Transifexのアカウント登録

アカウントがない場合は、Transifexでアカウントを作成する必要があります。
![スクリーンショット 2024-06-27 093910](https://github.com/furuhashilab/foss4gi18nJP/assets/134602960/67b8a4e7-890b-4eda-8b42-93c9a9e09fed)

1. [Transifexのウェブサイト](https://www.transifex.com/)にアクセスします。
2. 「Sign Up」ボタンをクリックし、必要な情報を入力してアカウントを作成します。Googleアカウントを使うこともできます。
3. 作成後、メールアドレスの確認を行います。
※ビジネスアカウント版有料アカウントに誘導される場合があるので、その対処方法を以下に書いてあります。

![Uploading スクリーンショット 2024-06-27 091941.png…]()


### Sign up チェック項目
Trasifexの新規アカウント作成時にどうしてもビジネスアカウント作成を要求される場合は下記の項目をクリアしているか確認してください！

* なるべく大学のWi-Fiではなく自宅のIPアドレス（自宅Wi-Fi or mobile data通信）から登録作業を行ってください。
* Gmailアカウントなどの、個人アカウントを使用します。
![スクリーンショット 2024-06-27 092025](https://github.com/furuhashilab/foss4gi18nJP/assets/134602960/1f2befdc-a754-47ab-978a-d495bce4e614)
* 組織名を問われた場合には「既存の組織に所属している」選択肢を選び、「QGIS」を選択したり「QGIS Desktop」等のプロジェクトに参加申請します。
![スクリーンショット 2024-06-27 092218](https://github.com/furuhashilab/foss4gi18nJP/assets/134602960/73ad89e8-b394-4238-9640-13d38c6d3b68)
![スクリーンショット 2024-06-27 092250](https://github.com/furuhashilab/foss4gi18nJP/assets/134602960/a71c23be-97dd-439a-9e1c-8cc573d77529)
![スクリーンショット 2024-06-27 092304](https://github.com/furuhashilab/foss4gi18nJP/assets/134602960/f8329089-8211-40a7-a2d8-c3039dbddd0f)
![スクリーンショット 2024-06-27 092318](https://github.com/furuhashilab/foss4gi18nJP/assets/134602960/c85af4f1-3058-4a28-9a22-7f4a4d03d980)
* 認証メールでアカウント認証したあとに、Projectに参加申請しないとリクエストが送られないので、要確認です。
![スクリーンショット 2024-06-27 092431](https://github.com/furuhashilab/foss4gi18nJP/assets/134602960/36f7c803-1a17-49ee-afaf-513bc73ef7ea)
* GitHub アカウントを紐づけると、ビジネスアカウントメールでなくてもなんとか切り抜けられます。

## QGISプロジェクトへの参加

次に、QGISの翻訳プロジェクトに参加します。

1. Transifexにログインします。
2. 「Explore Projects」をクリックし、「QGIS」を検索します。
3. 「QGIS」プロジェクトページで、「QGIS documentation」を選択し、「Join Team」をクリックし、翻訳したい言語（今回はJapanese）を選択します。
4. 承認を待ちます。承認が進まない場合は、先生に伝えてください。


### ページ指定して翻訳候補を絞る場合
1. QGISプロジェクトページに移動し、「QGIS documentation」を開き、右上の「翻訳」を選択します。
2. 「リソースを選択」のページに移動したら、左上の検索ボックスに翻訳したいサイトのURLを入力して検索します。その際、URLを「site/getinvolved/translated.html」→「site_getinvolved_translated」に変換します。
3. 翻訳するリソースをクリックすると、右側に翻訳エディタが開きます。
4. 上部分の未翻訳部分を選択し、下部分のエディタに対応する翻訳を入力します。
5. 各セグメントを翻訳し、「翻訳を保存」ボタンをクリックして保存します。
6. 右側の履歴に自分の翻訳文が反映されたら、「Save Translation」ボタンをクリックして保存します。


### 指定テキストを翻訳する場合
1. QGISプロジェクトページに移動し、「QGIS documentation」を開き、右上の「翻訳」を選択します。
2. 「リソースを選択」のページに移動したら、左下の「全リソース」をクリックします。
3. 次のページで、左上の検索ボックスにコピーした原文を貼り付け、検索します。
後の手順は上記と同じなので、参照してください。

## 日本語翻訳作業
翻訳作業を進めるときは、以下のルールに従ってください！
[JTF日本語標準スタイルガイド](https://www.jtf.jp/pdf/jtf_style_guide.pdf)


![スクリーンショット 2024-06-27 071431](https://github.com/furuhashilab/foss4gi18nJP/assets/134602960/95917361-4f7f-4cd6-9885-2a67bf526bc3)

![スクリーンショット 2024-06-27 071443](https://github.com/furuhashilab/foss4gi18nJP/assets/134602960/7603c829-789a-4085-9d93-1eebc0ae6beb)



## 参考資料
参考リンク:

1. [QGIS Desktopユーザーガイド/マニュアル(QGIS 3.28)](https://docs.qgis.org/3.28/ja/docs/user_manual/introduction/general_tools.html#layers-panel)

2. [Transifexのウェブサイト](https://www.transifex.com/)

3. [JSGI2.0の解説　用語集](https://www.gsi.go.jp/GIS/stdind/stdindpdf/jsgi_inst.pdf)

---

出典:

QGIS Development Team. (2022). *QGIS Desktopユーザーガイド/マニュアル(QGIS 3.28)*. Retrieved from [https://docs.qgis.org/3.28/ja/docs/user_manual/introduction/general_tools.html#layers-panel](https://docs.qgis.org/3.28/ja/docs/user_manual/introduction/general_tools.html#layers-panel)

Transifex Development Team. (n.d.). *Transifexのウェブサイト*. Retrieved from [https://www.transifex.com/](https://www.transifex.com/)

Geospatial Information Authority of Japan. (n.d.). *JSGI2.0の解説　用語集*. Retrieved from [https://www.gsi.go.jp/GIS/stdind/stdindpdf/jsgi_inst.pdf](https://www.gsi.go.jp/GIS/stdind/stdindpdf/jsgi_inst.pdf)


## FAQ こんなときどうする？
ここで筆者が質問したこととその回答を紹介します。

### [用語集の利用について]

**Q1.翻訳の際に、画面右側に(赤い丸で囲ってあるところ)用語集が表示されるのですがこれはこの用語を必ず使用しなければならないのでしょうか。**

![image](https://github.com/furuhashilab/foss4gi18nJP/assets/109644794/29aad348-080b-4104-a002-c59c89858ece)

**A.** 内容を見てみて妥当なら用語集のテキストを利用してください。


### [翻訳の"提案"とは？]

**Q2.翻訳画面に、"一件の提案が利用可能"と表示される(赤い丸で囲ってあるところ)のですがこれはAIがこの翻訳を提案しているのでしょうか。だとしたら、手作業で人間が翻訳する必要はないのでは？と思ってします...また、この提案はどのような意図で表示されているのでしょうか。**　

![image](https://github.com/furuhashilab/foss4gi18nJP/assets/109644794/549d5abd-befa-47e0-a07a-4273eb85d179)

**A.** 同じような文章が過去に翻訳されている場合AIが提案してきています。翻訳前の文章ものっているので、提案の翻訳前文章と翻訳したい文章の比較をまずしてみて差異がないかチェックしてみるといいと思います。英文の文章の差異がある場合は差異の部分を提案文章に取り入れたものを翻訳文章にしてみるといいと思います。また提案文章も他の人が翻訳したものが利用されているので翻訳品質にはばらつきがあります。品質を見たうえで修正したほうがよければ修正してください。


### [翻訳時にエラーが起きた時の対処法]

**Q3.翻訳を保存しようとすると、エラーが起きてしまいます。対処法を教えていただきたいです。**

![image](https://github.com/furuhashilab/foss4gi18nJP/assets/109644794/3fe07441-9aa2-46df-a474-2c8c01ecbb78)

**A.** 翻訳文章の最後によく見ると改行のマークがついてます。文章の終了行最後に改行マークがついた後にもう1個改行マークがついているようです。最後に追加された改行が何も文章の無い行とみなされているようでエラーが発生しているようなので最後の改行マークを削除して試してみてください。



### [Warning警告の対処法]

**Q4.無視しても問題ないwarningの特徴などあれば教えていただきたいです。現段階では、自信をもって判断できていないです。**

![image](https://github.com/furuhashilab/foss4gi18nJP/assets/109644794/7fd4f42c-06e0-4a2c-b2c1-4084f79cf8b8)

**A.** これは場合によります。エラーでなければ警告なので内容をみて判断するしかないです。疑問符は無いとかいう警告がでることがありますが日本語で疑問形で終わっていればいいですが、人によってはクエスチョンマークをつけていることもあります。このあたりは現状で明文化されていないQGIS翻訳の日本語のガイドラインみたいなものをつくらないと判断できないところです。



### **[特別な翻訳をしなければならない部分（rst 文）について]**

**Q5.特殊記号のようなマークは、和訳文でどの位置に入れるべきでしょうか。アドバイスいただきたいです。**

![image](https://github.com/furuhashilab/foss4gi18nJP/assets/109644794/f3a12903-3e7e-4cb5-8ac2-6783b80c3390)

**A.** 例示のものは特殊ケースです。ref: のあとの部分は文書の他の部分に対する参照なので翻訳してはいけません。
[ここ](https://docs.qgis.org/3.34/ja/docs/documentation_guidelines/do_translations.html)の4.2.3あたりに説明があります。



