# MRO — コンサル資料作成ワークスペース

Claude Code でパワポ資料(ドキュメンテーション)を作るための土台。使い込みながら育てる前提。

## フォルダ構成
| パス | 役割 |
|---|---|
| `CLAUDE.md` | Claudeへの常設ルール(毎回自動で読まれる) |
| `00_inbox/` | 受領資料・議事メモ・生データの置き場(未整理) |
| `01_projects/<案件名>/` | 案件ごとの作業場。`_template/` をコピーして作る |
| `templates/` | 各工程の雛形(brief / storyline / slide-spec / review / sources) |
| `knowledge/` | 文体規約・フレームワーク・用語集・学びログ(育てる資産) |
| `.claude/skills/` | 工程別スキル(下表) |

## 標準ワークフローとスキル
| 工程 | スキル | 呼び出し例 |
|---|---|---|
| 0. 案件立ち上げ | `project-kickoff` | 「新案件 ○○社_営業改革 を立ち上げて」 |
| 1. 議事録・インプット整理 | `meeting-notes` | 「00_inbox のメモを整理して」 |
| 2. ストーリーライン | `storyline` | 「ストーリーラインを作って」 |
| 3. スライド設計 | `slide-spec` | 「ストーリーからスライド仕様を作って」 |
| 4. 作成 | `build-deck` | 「仕様から.pptxを作って(まず3枚)」 |
| 5. レビュー | `deck-review` | 「役員目線でレビューして」 |
| 6. 数値・出典チェック | `source-check` | 「数字と出典を突合して」 |

## 育て方
1. 案件ごとに、直された点・うまくいった型を `knowledge/lessons-learned.md` に追記(Claudeに「学びを記録して」と頼むだけ)
2. 3回同じ指摘が出たら `knowledge/style-guide.md` か該当スキルに昇格
3. 会社のテンプレpptxは `templates/master.pptx` に置く

## 守秘
`01_projects/*` と `00_inbox/*` は `.gitignore` で除外済み。クライアント機密はコミットしない。
