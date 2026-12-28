# GearTurnaround v1.0.0 機材貸出デスク

[正式配布ZIP](GearTurnaround-v1.0.0.zip) · [English](README.md) · [MIT](LICENSE)

小規模制作チームの架空機材を対象に、予約、引渡し、延滞・破損返却、点検、計画停止、代替割当の比較と明示確定、監査・履歴分岐・復元を一体化した無料オフラインアプリです。

## 起動

[ZIP](GearTurnaround-v1.0.0.zip) を取得して展開し、**展開後のGearTurnaroundフォルダ内**でPython 3.11以上を使い実行します。

```sh
python -m gear.server --db gear-turnaround.sqlite3 --port 8777
```

ブラウザで http://127.0.0.1:8777 を開きます。初期データは架空で、実行時のログイン・外部通信・課金は不要です。

リポジトリ取得後に照合して展開する場合：

```sh
python verify_bundle.py GearTurnaround-v1.0.0.zip SHA256SUMS --extract gear-extracted
cd gear-extracted/GearTurnaround
python -m gear.server --db gear-turnaround.sqlite3 --port 8777
```

存在しない展開先を指定。[外側SHA-256](SHA256SUMS)及び内部の全member manifestを検証します。暗号学的な配布元証明ではありません。

## デモ

概要でCAM-Aの延滞と影響予約を確認し、別画面で代替割当を非破壊比較・明示確定。破損/通常返却・点検・再貸出を記録し、履歴検証、JSONバックアップ、CSV、過去revision分岐で元の台帳を残したまま復元できます。詳細な日英資料、合成例、設計と試験はZIP内に収録しています。

既存のSnipe-IT・ERPNextにも成熟した資産管理機能があります。本作は単一操作者・小規模制作機材プール・返却準備時間・代替案比較・履歴復旧に限定し、物理安全性、現場需要、複数ユーザー認証を保証しません。

## 検証実績

[開発版CI成功 run 52281803642](https://github.com/Masanori-Spec/gear-turnaround/actions/runs/52281803642)（2026年12月28日）。開発ZIP SHA `e3b1e0f9d1d20655cedfda5618494371224dcea0c0d2eb5ef7b97b3f3ef6cf5f` の外側/全member照合・改変拒否3件、26テスト（独立探索1,000比較を含む）、実Chromium 151の14検査（外部通信0・ページエラー0）合格。実機スマートフォン、他ブラウザ、手動スクリーンショット目視は未検証です。

正式配布v1.0.0は検証済みアプリ・テストのバイトをそのまま保持しています（画面内部の0.1.0開発版表記も保持）。配布資料とZIP選択を変更し、正確な正式ZIPを対象とした[CI workflow](.github/workflows/verify.yml)は公開後に別途実行します。最新のActions結果を参照してください。標準Ubuntu runner、公式Playwright、artifacts・有料runnerなし。

MIT。
