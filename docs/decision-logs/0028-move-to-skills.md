---
category: architecture
checked: fb4b40f
---

# decision-log と change-history の正本を、MichinaoShimizu/skills に移すことにした

## ステータス

Active：正本は `MichinaoShimizu/skills` の `decision-log/` と `change-history/`。このリポジトリは移転を案内し（`README.md`）、スキルとサブエージェントはここでは直さない（`CLAUDE.md`）。プラグインと `tools/install.sh`（DL-11）、版の仕組み（DL-12）は残してあり、入れ方はまだ動く。

## 起きたこと

- 2026-12-23 スキルの本体・サブエージェントの定義・テストを v0.14.0 から `MichinaoShimizu/skills` に写し（[skills#10][skills10]）、このリポジトリに移転の案内を足した（ブランチ claude/loving-archimedes-bt3uwi。作成 @MichinaoShimizu）

## 理由

記録あり：@MichinaoShimizu が、`skills` からリンクするだけの案に「リンクじゃなくとりこみたい」と答え、どちらを正本にするかの問いに「Skills正本」と決めた（会話 2026-12-23）。問いを出した Claude は、同じスキルが両方にあると、片方だけ直したときにずれることを挙げていた。取り込みたい理由そのものは書かれていない。

ほかの案：`skills` の README にリンクだけを載せる案は取らなかった。

## 分かっていないこと

- プラグインで入れた人に、`skills` から更新を届ける方法を用意するか（@MichinaoShimizu に聞く）。
- `evals/` とこのリポジトリの Decision log を `skills` に移すか、このリポジトリをアーカイブするか（@MichinaoShimizu に聞く）。

[skills10]: https://github.com/MichinaoShimizu/skills/pull/10
