### にゃそこん初号機、OSS版。

- 背景色、スタイルシートで設定済み。

- トップイメージ画像、htmlタグで設定済み。

- インターネット接続が必須ではなくなりました。

```markdown
# ./stand.rb 26 line
# url = 'http://github.com/GitHub_Account_Name.atom'
url = 'http://github.com/takkii.atom'
```

※ シンプルな設計、カスタマイズも可能です。

#### takkii/nyasocom_frame

```markdown
# 複製後、bundle installします
gem build nyasocom_frame.gemspec

gem install nyasocom_frame
```

※ nyasocom_ossのWebフレームワークとして使用できます。

#### 環境構築と起動

```markdown
cd nyasocom_oss

bundle install

gem build nyasocom_oss.gemspec

gem install nyasocom
```

※ 展開したプロジェクト上でnyasocomを実行します。

```markdown
# ライセンス情報
heat

# バージョン表記
heat -v

# nyasocom_ossを複製
heat init

# nyasocom_frame v1.2.2 ~
heat ichi

# ひな形自動生成
heat new [フォルダ名]
heat new example

# ヘルプ、ドキュメント
heat -h

# フォルダ構成先
cd example

# 依存ライブラリ解消
bundle update

# ローカルサーバ起動
rackup

or

nyasocom

# GitHub/takkii (初期値)、rss.xmlのRSSフィードを更新

> cd nyasocom_oss/web

> rm -rf rss.xml

> ruby feedjira.rb

※ rss.xmlを削除してから再度、対象ファイルを生成してください。
```

|[にゃそこんフレーム](https://github.com/takkii/nyasocom_frame/wiki/manual)|[ローカルホスト確認](http://localhost:9292/)|
|:-:|:-:|

#### コンテナ化

```markdown
# クローン先に移動
cd nyasocom_oss

# Docker、環境構築
docker compose build

# ❌ rubygems依存ライブラリを参照できないため
docker compose build --no-cache

# Docker、rackup起動
docker compose up

# Docker、デーモン起動
docker compose up -d

# Docker、停止
docker compose down
```

[ローカルホスト](http://localhost/)で確認します。

#### 思い出

> 食品関係でパートをしていたとき、やりたくもないことだったので行き詰まっていました。ずっと苦しかった。奥さんが、「自分のしたいことをしたらいいよ」とPCを渡してくれました。それが当時珍しかったタブレットPC。それで、SinatraでRSSアンテナを1から組みました。にゃそこん参ぴーじーるんがでブログを書くようになり、プランが有料化し無料枠がなくなったherokuを一度退会して、稼働していたにゃそこん初号機をOSS化することにしました。何年もherokuの無料枠でにゃそこん初号機を稼働していたので、安定はしていると想います。

#### 仕様

```markdown
# 2022/10/31 にゃそこん初号機、OSS活動開始

※ チェックボックス更新。
```

- [x] Dockerコンテナ化、記述追加でNginx対応済み、SSL化も可能。SSL対応には、独自ドメインと稼働先サーバが必要。

- [x] 画像が表示されていた箇所のレイアウト調整。

- [x] GitHubでスポンサーを募集しています。RSSアンテナを使うときに検討願います。

- [x] スポンサーボタンから任意の金額で、私のOSS活動を支えてください。

- [x] Rubygems、GitHub Packageに登録。使いやすく進化しました。

- [x] nyasocomコマンド、rackupに依存しています。直接、stand.rbを起動します。

- [x] rss.xmlを生成しRSSフィードを書き出すことで、毎回インターネットアクセスを必要としない仕様にしました。

- [x] RSSフィード、レイアウトを修正前に戻しました。ハイパーリンクもあります。

- [x] RSSフィード、時差に対応しました。日本時間で表示します。

- [x] neoruby-debugger側新機能対応、Rubygems/readaptをnyasocom_oss/Gemfileに追加しました。

- [x] Dockerコマンドの動作検証、完了。

- [x] feedjira.rb、rss.xmlを削除するか選択(yes/no)を入力待ちで求めるようにしました。Tab補完も使えます。

#### 依存ライブラリのライセンス

> license_finder

```markdown
LicenseFinder::Bundler: is active for '/home/takkii/GitHub/nyasocom_oss'

Dependencies that need approval:
ast, 2.4.2, MIT
backport, 1.2.0, MIT
base64, 0.2.0, "Simplified BSD, ruby"
bigdecimal, 3.1.8, "Simplified BSD, ruby"
bundler, 2.5.11, MIT
crass, 1.0.6, MIT
csv, 3.3.0, "Simplified BSD, ruby"
diff-lcs, 1.5.1, "Artistic-2.0, GPL-2.0-or-later, MIT"
eventmachine, 1.2.7, "GPL-2.0, ruby"
feedjira, 3.2.3, MIT
htmlbeautifier, 1.4.3, MIT
httparty, 0.22.0, MIT
json, 2.7.2, ruby
language_server-protocol, 3.17.0.3, MIT
license_finder, 7.2.1, MIT
loofah, 2.22.0, MIT
mini_mime, 1.1.5, MIT
multi_json, 1.15.0, MIT
multi_xml, 0.7.1, MIT
mustermann, 3.0.0, MIT
nio4r, 2.7.3, "MIT, Simplified BSD"
nokogiri, 1.16.6, MIT
observer, 0.1.2, "Simplified BSD, ruby"
parallel, 1.25.1, MIT
parser, 3.3.3.0, MIT
puma, 6.4.2, "New BSD"
racc, 1.8.0, "Simplified BSD, ruby"
rack, 3.1.6, MIT
rack-protection, 4.0.0, MIT
rack-session, 2.0.0, MIT
rack-test, 2.1.0, MIT
rackup, 2.1.0, MIT
rainbow, 3.1.1, MIT
rake, 13.2.1, MIT
readapt, 2.0.0, MIT
regexp_parser, 2.9.2, MIT
rexml, 3.3.1, "Simplified BSD"
rspec, 3.13.0, MIT
rspec-core, 3.13.0, MIT
rspec-expectations, 3.13.1, MIT
rspec-mocks, 3.13.1, MIT
rspec-support, 3.13.1, MIT
rubocop, 1.64.1, MIT
rubocop-ast, 1.31.3, MIT
ruby-progressbar, 1.13.0, MIT
ruby2_keywords, 0.0.5, "Simplified BSD, ruby"
rubyzip, 2.3.2, "Simplified BSD"
sax-machine, 1.3.2, MIT
sinatra, 4.0.0, MIT
sinatra-contrib, 4.0.0, MIT
strscan, 3.1.0, "Simplified BSD, ruby"
thor, 1.3.1, MIT
tilt, 2.4.0, MIT
tomlrb, 2.0.3, MIT
unicode-display_width, 2.5.0, MIT
webrick, 1.8.1, "Simplified BSD, ruby"
with_env, 1.1.0, MIT
xml-simple, 1.1.9, MIT
```

更新： 2024/07/20