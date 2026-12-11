# 更新テンプレート

サイトに業績や活動を追加するときの手順とテンプレート。どの場合も、日本語と英語の両方を同時に更新する。事実（日付・題目・著者順・役割）は本人の説明か一次資料で確認し、出典の扱いは [SITE_CONTENT.md](../SITE_CONTENT.md#業績を追記するときの確認) に従う。

| ファイル                                                       | 貼り付け先                              |
| -------------------------------------------------------------- | --------------------------------------- |
| [`papers.bib`](papers.bib)                                     | `_bibliography/papers.bib`              |
| [`activity.yml`](activity.yml)                                 | `_data/activities.yml`                  |
| [`publication_translations.yml`](publication_translations.yml) | `_data/publication_translations.yml`    |
| [`profile.yml`](profile.yml)                                   | `_data/profile.yml`（受賞・インターン） |

このフォルダはサイトのビルド対象外。

## 場合ごとの手順

### プレプリントを公開した

1. `papers.bib` の「プレプリント（査読中）」を追加する。査読状況が「査読中」でなければ、テンプレートのコメントに従って `review_status` を変える。
2. `activity.yml` の「プレプリント公開（査読中）」を追加する。査読中でなければ「Under review」「査読中」の語を消す。
3. ホームの主な論文に出すなら `selected = {true}` を足す。

### 論文が採択された・出版された

1. `papers.bib` に「論文誌」または「国際会議」を追加する。DOIや巻号が後で決まる場合は、分かった時点で追記する。
2. 同じ論文のプレプリントがある場合は、残すか出版版に置き換えるかを決める。置き換えるなら、プレプリント公開の活動の `work` を出版版のキーに変える。
3. `activity.yml` の「論文採択」を追加する。採択通知日が分からなければ、公開日や会議月を使い `date_note` を付ける。
4. 書誌に `summary` や `award` を書いたら、`publication_translations.yml` に英語版を追加する。

### 論文誌の論文が国際会議のJournal-First Trackに採択された

1. 書誌の該当論文に `journal_first = {<会議の略称 年>}` を足す（例: `journal_first = {ICSE 2027}`）。論文カードに日英の表示が出る。
2. `activity.yml` の「論文採択」を追加する。`work` は論文誌版の書誌キーにする。

### 研究会・ポスターで発表した

1. `papers.bib` に「国内研究会」または「ポスター」を追加する。
2. 題名や掲載先が日本語なら `publication_translations.yml` に英語題名（`translated_title: true`）と `venue` を追加する。初めて出る共著者は `authors` にも追加する。
3. `activity.yml` の「研究会発表」または「ポスター発表」を追加する（`work_page: presentations`）。

### 受賞した

1. `profile.yml` の「受賞」を `_data/profile.yml` の `awards` の先頭に追加する。
2. `activity.yml` の「受賞」を追加する。
3. 論文に対する賞なら、書誌に `award` を、`publication_translations.yml` に英語の `award` を追加する。

### その他

- **インターン**: `profile.yml` の「インターン」を `internships` の先頭に追加する。
- **プレスリリース・勉強会の運営など**: `activity.yml` の該当ブロックを使う。
- **研究分野のキーワード**: `profile.yml` の「研究分野」を参照。

## 最後に

リポジトリのルートで次を実行し、ビルドと日英の表記の照合を通す。

```sh
docker compose run --rm --no-deps --entrypoint sh jekyll -c 'bundle exec jekyll build && bundle exec ruby bin/check_preprints.rb'
```

`docker compose up` で <http://localhost:8080> を開き、追加した項目を日英それぞれで確認する。

- [ ] ホームの「最近の活動」に意図した6件が並んでいる
- [ ] 活動から論文・発表の詳細へ移動でき、関連リンクが一次資料を開く
- [ ] 英語ページに日本語の要約・受賞名が残っていない
- [ ] `npx prettier . --write` で整形した
