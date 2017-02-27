Simple Corporate はコーポレートサイトを構築するのに必要な様々な仕組みが提供されています。実際のカスタマイズ方法を解説します。

## テーマ共通の設定
すべてのテンプレートで共通化されている設定は `テーマ設定` テンプレートでおこないます。

### 全ページ共通の「meta keywords」を設定する
初期状態では、テーマが適用されたブログの名前と、公開しているウェブページのタイトルが `metakeywords` 変数に格納され、各ページの meta keywords として利用されます。

`テーマ設定` テンプレートの `metakeywords` 変数を変更すればすべてのページの meta keywords を一括変更できます。

1. ページ上部のナビゲージョンから ブログ を選択する
1. サイドメニューから [デザイン] - [テンプレート] を選択する
1. [テーマ設定] テンプレートモジュールを編集する
1. metakeywords 変数を書き換える
1. [変更を保存]ボタンをクリックする
1. 再構築する

```HTML
<mt:ignore>全ページ共通 meta keywords</mt:ignore>
<mt:setvarblock name="metakeywords"><mt:blogname>,<mt:pages><mt:pagetitle>,</mt:pages></mt:setvarblock>
```

テンプレートごとに変更する場合は、各テンプレートに記述されている meta keywords を変更してください。

### Facebook へのリンクを設定する
Facebook のリンク先 URL を設定するとすべてのページのヘッダーに Facebook へリンクするアイコンが表示されます。

1. ページ上部のナビゲージョンから ブログ を選択する
1. サイドメニューから [デザイン] - [テンプレート] を選択する
1. [テーマ設定] テンプレートモジュールを編集する
1. facebook 変数を書き換える
1. [変更を保存]ボタンをクリックする
1. 再構築する

```HTML
<mt:ignore>Facebookページのurlを設定するとヘッダーにfacebookのアイコンが表示されます</mt:ignore>
<mt:setvarblock name="facebook">xxxxx</mt:setvarblock>
````

URL は Facebook ページへの完全な URL を指定します。

![Facebook ページの URL](https://github.com/movabletype/mt-theme-SimpleCorporate/blob/master/assets/facebook-link.png)

### Twitter へのリンクを設定する
Twitter のリンク先 URL を設定するとすべてのページのヘッダーに Twitter へリンクするアイコンが表示されます。

1. ページ上部のナビゲージョンから ブログ を選択する
1. サイドメニューから [デザイン] - [テンプレート] を選択する
1. [テーマ設定] テンプレートモジュールを編集する
1. twitter 変数を書き換える
1. [変更を保存]ボタンをクリックする
1. 再構築する

```HTML
<mt:ignore>Twitterのurlを設定するとヘッダーにTwitterのアイコンが表示されます</mt:ignore>
<mt:setvarblock name="twitter">xxxxx</mt:setvarblock>
````

URL は Twitter アカウントへの完全な URL を指定します。

![Twitter アカウントページの URL](https://github.com/movabletype/mt-theme-SimpleCorporate/blob/master/assets/twitter-link.png)

### Google+ へのリンクを設定する
Google+ のリンク先 URL を設定するとすべてのページのヘッダーに Google+ へリンクするアイコンが表示されます。

1. ページ上部のナビゲージョンから ブログ を選択する
1. サイドメニューから [デザイン] - [テンプレート] を選択する
1. [テーマ設定] テンプレートモジュールを編集する
1. google 変数を書き換える
1. [変更を保存]ボタンをクリックする
1. 再構築する

```HTML
<mt:ignore>Google+のurlを設定するとヘッダーにGoogle+のアイコンが表示されます</mt:ignore>
<mt:setvarblock name="google">xxxxx</mt:setvarblock>
````

URL は Google+ アカウントへの完全な URL を指定します。

![Google+ アカウントページの URL](https://github.com/movabletype/mt-theme-SimpleCorporate/blob/master/assets/google-link.png)

### OGPで使用する Facebook の AppID を設定する
Facebook の AppID を設定すれば、Open Graph が利用できるようになります。

1. ページ上部のナビゲージョンから ブログ を選択する
1. サイドメニューから [デザイン] - [テンプレート] を選択する
1. [テーマ設定] テンプレートモジュールを編集する
1. fbAppId 変数を書き換える
1. [変更を保存]ボタンをクリックする
1. 再構築する

```HTML
<mt:Ignore>OGP で利用する Facebook の AppID や、ツイートに含める Twitter のアカウントを記述します。</mt:Ignore>
<mt:SetVarBlock name="fbAppId"></mt:SetVarBlock>
```

### Twitter の ツイート元を設定する
ツイートボタンからツイートするときのツイート元を指定できます。

1. ページ上部のナビゲージョンから ブログ を選択する
1. サイドメニューから [デザイン] - [テンプレート] を選択する
1. [テーマ設定] テンプレートモジュールを編集する
1. twitterVia 変数を書き換える
1. [変更を保存]ボタンをクリックする
1. 再構築する

```HTML
<mt:Ignore>OGP で利用する Facebook の AppID や、ツイートに含める Twitter のアカウントを記述します。</mt:Ignore>
<mt:SetVarBlock name="twitterVia"></mt:SetVarBlock>
```

### ソーシャルボタンの表示を設定する
個別ページに表示されるソーシャルボタンの表示・非表示を指定できます。

1. ページ上部のナビゲージョンから ブログ を選択する
1. サイドメニューから [デザイン] - [テンプレート] を選択する
1. [テーマ設定] テンプレートモジュールを編集する
1. 「socialButton」から始まる変数のうち、表示したいボタンを `1` にし、表示したくないボタンは `0` にする
1. [変更を保存]ボタンをクリックする
1. 再構築する

```HTML
<mt:SetVarBlock name="socialButtonFacebook">1</mt:SetVarBlock>
<mt:SetVarBlock name="socialButtonTwitter">1</mt:SetVarBlock>
<mt:SetVarBlock name="socialButtonGoogle">1</mt:SetVarBlock>
<mt:SetVarBlock name="socialButtonHatena">1</mt:SetVarBlock>
<mt:SetVarBlock name="socialButtonPocket">1</mt:SetVarBlock>
<mt:SetVarBlock name="socialButtonLine">1</mt:SetVarBlock>
```


## faviconを変更する
Simple Corporate はfaviconを任意の画像に変更することができます。

1. ページ上部のナビゲージョンから ブログ を選択する
2. サイドメニューから [アイテム] - [新規] を選択する
3. [ファイルを選択] ボタンをクリックして画像アイテム（幅 16px * 16px もしくは、 32px * 32px を推奨）をアップロードする
4. アップロードした画像アイテムをクリックする
5. タグ欄に @SITE_FAVICON と入力し、ページ下部の [変更を保存] ボタンをクリックする

再構築を行うと、アップロードした画像がfaviconとして設定されます。

## og:imageを設定する
Simple Corporate はog:imageに任意の画像を設定することができます。ブログ記事には個別のog:imageを設定することも可能です。

### 全ページ共通のog:imageを設定する

1. ページ上部のナビゲージョンから ブログ を選択する
2. サイドメニューから [アイテム] - [新規] を選択する
3. [ファイルを選択] ボタンをクリックして画像アイテム（幅 1200px * 630px を推奨）をアップロードする
4. アップロードした画像アイテムをクリックする
5. タグ欄に @OG-IMAGE と入力し、ページ下部の [変更を保存] ボタンをクリックする

再構築を行うと、アップロードした画像がog:imageとして設定されます。

### ブログ記事に個別のog:imageを設定する

1. og:imageを設定したい記事の編集画面に移動する
2. 「メイン画像」に画像アイテム（幅 1200px * 630px を推奨）をアップロードする
3. [保存（更新）]ボタンをクリックする

## ヘッダーに表示されるロゴ画像を設定する
初期状態のSimple Corporate はヘッダーにSimple Corporate のロゴ画像が表示されます。このロゴ画像を任意の画像に変更することができます。

1. ページ上部のナビゲージョンから ブログ を選択する
2. サイドメニューから [アイテム] - [新規] を選択する
3. [ファイルを選択] ボタンをクリックして画像アイテム（高 50px を推奨）をアップロードする
4. アップロードした画像アイテムをクリックする
5. タグ欄に @SITE_LOGO と入力し、ページ下部の [変更を保存] ボタンをクリックする

再構築を行うと、アップロードした画像がロゴ画像として表示されます。

## 各ページに任意のmeta descriptionを設定する
初期状態のSimple Corporate はブログ名やブログの説明を組み合わせて自動的にtitleやmeta descriptionを出力しますが、各ページに任意のmeta descriptionを設定することもできます。

### TOPページのmeta descriptionを設定する
「インデックスページ」テンプレートの「meta description」フィールドに入力されている文字が優先されて出力されます。入力されていない場合は、ブログの「説明」が出力されます。

### 記事に個別のmeta descriptionを設定する
記事編集画面の「記事用 meta description」フィールドに入力されている文字が優先されて出力されます。入力されていない場合は、記事本文から120文字抽出されたものが出力されます。

### ウェブページに個別のmeta descriptionを設定する
記事編集画面の「ウェブページ用 meta description」フィールドに入力されている文字が優先されて出力されます。入力されていない場合は、ウェブページ本文から120文字抽出されたものが出力されます。