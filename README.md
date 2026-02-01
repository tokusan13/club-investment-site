# club-investment-site

週次投資パイプライン用の静的サイトリポジトリ（GitHub Pages）

## 概要

このリポジトリは、Analysis Repoから生成された公開安全JSONデータを保持し、GitHub Pagesで公開します。

## ディレクトリ構造

```
public/
  └── data/
      ├── latest.json          # 最新のrunデータへのエントリ
      ├── index.json           # run一覧
      ├── runs/
      │   └── YYYY-MM-DD.json # 各週のrunデータ
      └── performance/
          ├── latest.json      # 最新のパフォーマンスデータ
          ├── index.json       # パフォーマンス履歴
          └── summary.json     # 累計勝率サマリー
```

## データ更新

データは `club_investment` (Analysis Repo) の週次パイプラインから自動的にコピーされます。

手動で更新する場合は：
```bash
# Analysis Repoからデータをコピー
cp -r /path/to/club_investment/runs/YYYY-MM-DD/site_data/* public/data/
```

## GitHub Pages設定

1. リポジトリの Settings > Pages に移動
2. Source を `main` ブランチの `/ (root)` に設定
3. サイトは `https://<username>.github.io/club-investment-site/` で公開されます

## 注意事項

- このリポジトリには**公開安全な情報のみ**が含まれます
- 保有情報（単価・株数・口座情報）は絶対に含まれません
- データはJSON形式で提供され、フロントエンドから `fetch` で取得できます
