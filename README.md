# ffxi-lutris-jp

FINAL FANTASY XI（日本版）を Linux の [Lutris](https://lutris.net/) でインストールするためのスクリプトです。

2026年12月9日に公式のインストーラーが刷新され、分割ファイルを直接ダウンロードする方式から、公式ダウンローダーを使う方式に変わりました。これにより、lutris.net にある日本版のインストールスクリプト（Wine Full (JP)）は、そのままでは使えなくなっています。

このスクリプトは、公式ダウンローダーで作った `FFXIFullSetup_JP` フォルダを使ってインストールするように、元のスクリプトを書き換えたものです。

## 必要なもの

- Lutris が入った Linux 環境
- 公式ダウンローダー `FFXIDownloaderJP.exe`
  - [ファイナルファンタジーXI 公式サイト](https://www.playonline.com/ff11/) のダウンロードページで、使用許諾に同意して入手してください。
- PlayOnline のアカウントと、FINAL FANTASY XI の登録コード（またはフリートライアル）

## 使い方

1. **セットアップ用フォルダを作る**
   `FFXIDownloaderJP.exe` を実行し、ダウンロードが終わると、選んだ保存先に `FFXIFullSetup_JP` フォルダができます（約6.5GB）。Windows で作ったフォルダを Linux にコピーしてもかまいません。
2. **スクリプトを読み込む**
   `ffxi-jp-full-local-setup.yml` をダウンロードし、Lutris の「＋」から「Install from a local install script」を選んで、このファイルを指定します。
   ターミナルから `lutris -i ffxi-jp-full-local-setup.yml` でも読み込めます。
3. **フォルダを選ぶ**
   インストールの途中でフォルダを選ぶ画面が出るので、`FFXIFullSetup_JP` フォルダを選びます（中に `FFXISetup.exe` があるフォルダです）。
4. インストールが終わったら、Lutris から起動して PlayOnline にログインし、最新のデータをダウンロードしてください。

`FFXIFullSetup_JP` フォルダは、スクリプトからは移動も削除もしません。入れ直すときに、同じフォルダをもう一度使えます。

## 元のスクリプトとの違い

元にしたのは、lutris.net の「FINAL FANTASY XI Online - Wine Full (JP)」です。

| 項目 | 元のスクリプト | このスクリプト |
|---|---|---|
| インストーラーの入手 | 分割ファイル5本を自動でダウンロード | 公式ダウンローダーで作ったフォルダを選ぶ |
| dgVoodoo | 2.78.2 | 2.8（FF11 の霧の修正入り） |
| ロケール | 指定なし | ja_JP.utf8 |

PlayOnline と FF11 のインストール方法（MSI を直接インストール）、d3dcompiler の導入、dgVoodoo の配置と設定、DLL の読み込み設定は、元のスクリプトと同じです。

## 注意点

- Wine の版や DXVK の設定は、スクリプトでは固定していません。環境に合わせて、Lutris のゲーム設定画面で調整してください。
- ロケールに ja_JP.utf8 を指定しているので、Linux 側に日本語ロケールが入っている必要があります（`locale -a` で確認できます）。
- このリポジトリには、Square Enix のファイルも dgVoodoo の本体も含まれていません。Square Enix のファイルはユーザーが公式から入手したものを使い、dgVoodoo は Wayback Machine に保存された公式配布の zip から、インストール時に取得します（元のスクリプトと同じ入手方法です）。
- FINAL FANTASY XI および PlayOnline は株式会社スクウェア・エニックスの登録商標です。このスクリプトは非公式のもので、スクウェア・エニックスとは関係ありません。

## ライセンス

[MIT License](LICENSE)
