### にゃそこん初号機、OSS版。

> RSSアンテナの枠組み

- 背景画像などのカスタマイズは各ユーザ側で行います。

- フォントもカスタマイズできるようにコメント化しました。

```ruby
# ./stand.rb 22行目を変更
# url = 'http://github.com/takkii.atom'
url = 'http://github.com/GitHubアカウント名.atom'
```

※ これで自分のGitHubでの活動履歴が見られるようになります。

#### ローカル環境で実行

- [x] Windows
- RubyInstaller2
- Ruby-3.2.2

- [x] UNIX (MacOS, Linuxkernel)
- rbenv
- ruby-3.2.2

※ 必須、gitコマンド必要とgithubに公開鍵登録です。

> gem install nyasocom_frame

#### にゃそこんOSS生成後

> cd nyasocom_oss

> gem install himekuri-0.1.8.gem

※ himekuriは、依存ライブラリです。

```markdown
# ライセンス情報
heat

# バージョン表記
heat -v

# nyasocom生成
heat init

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
```

|[にゃそこんフレーム](https://github.com/takkii/nyasocom_frame/wiki/manual)|[ローカルホスト確認](http://localhost:9292/)|
|:-:|:-:|

#### コンテナ化

```markdown
# クローン先に移動
cd nyasocom_oss

# Docker、環境構築
docker-compose build

# Docker、rackup起動
docker-compose up

# Docker、デーモン起動
docker-compose up -d

# Docker、停止
docker-compose down
```

[ローカルホスト](http://localhost/)で確認します。

#### 思い出

> 食品関係でパートをしていたとき、やりたくもないことだったので行き詰まっていました。ずっと苦しかった。奥さんが、「自分のしたいことをしたらいいよ」とPCを渡してくれました。それが当時珍しかったタブレットPC。それで、SinatraでRSSアンテナを1から組みました。にゃそこん参カスタムでブログを書くようになり、herokuを退会して、稼働していたにゃそこん初号機をOSS化することにしました。何年もherokuでにゃそこん初号機を稼働していたので、安定はしていると想います。

#### 追記

```markdown
# 2022/10/31

※ 仕様、チェックボックス更新。
```

- [x] Dockerコンテナ化、記述追加でNginx対応済み、SSL化も可能。SSL対応には、独自ドメインと稼働先サーバが必要。

- [x] 画像が表示されていた箇所のレイアウト調整。

- [x] GitHubでスポンサーを募集しています。RSSアンテナを使うときに検討願います。

- [x] スポンサーボタンから任意の金額で、私のOSS活動を支えてください。

#### 依存ライブラリのライセンス

> license_finder

```markdown
LicenseFinder::Bundler: is active

Dependencies that need approval:
bundler, 2.4.20, MIT
crass, 1.0.6, MIT
diff-lcs, 1.5.0, "Artistic-2.0, GPL-2.0+, MIT"
feedjira, 3.2.2, MIT
himekuri, 0.1.8, MIT
httparty, 0.21.0, MIT
license_finder, 7.1.0, MIT
loofah, 2.21.4, MIT
mini_mime, 1.1.5, MIT
multi_json, 1.15.0, MIT
multi_xml, 0.6.0, MIT
mustermann, 3.0.0, MIT
nio4r, 2.5.9, MIT
nokogiri, 1.15.4, MIT
puma, 6.4.0, "New BSD"
racc, 1.7.1, "Simplified BSD, ruby"
rack, 2.2.8, MIT
rack-protection, 3.1.0, MIT
rack-test, 2.1.0, MIT
rake, 13.0.6, MIT
rexml, 3.2.6, "Simplified BSD"
rspec, 3.12.0, MIT
rspec-core, 3.12.2, MIT
rspec-expectations, 3.12.3, MIT
rspec-mocks, 3.12.6, MIT
rspec-support, 3.12.1, MIT
ruby2_keywords, 0.0.5, "Simplified BSD, ruby"
rubyzip, 2.3.2, "Simplified BSD"
sax-machine, 1.3.2, MIT
sinatra, 3.1.0, MIT
sinatra-contrib, 3.1.0, MIT
thor, 1.3.0, MIT
tilt, 2.3.0, MIT
tomlrb, 2.0.3, MIT
with_env, 1.1.0, MIT
xml-simple, 1.1.9, MIT
```

更新： 2023/10/20