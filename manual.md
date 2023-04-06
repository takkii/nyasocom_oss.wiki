### にゃそこん初号機、OSS版。

> RSSアンテナの枠組み

※ 好きな背景などを入れてカスタマイズは各ユーザ側で行います。

```ruby
# ./stand.rb 22行目を変更
# url = 'http://github.com/takkii.atom'
url = 'http://github.com/GitHubアカウント名.atom'
```

※ これで自分のGitHubでの活動履歴が見られるようになります。

#### ローカル環境で実行

> 例

- Windows環境
- RubyInstaller2
- Ruby-3.2.2 (Gemfile内更新: 2023/04/06)

※ UNIXは、rbenvなどでruby-3.2.2を入れてください。

```markdown
git clone git@github.com:takkii/nyasocom_oss.git

cd nyasocom_oss

bundle update

rackup
```

[ローカルホスト](http://localhost:9292/)で確認します。

#### 動作するには

```markdown
# GitHubからクローン
git clone git@github.com:takkii/nyasocom_oss.git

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