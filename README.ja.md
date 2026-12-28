# GearTurnaround · 機材貸出デスク

**開発版 0.1.0（正式版ではありません）。** [English](README.md)

小規模制作チームを想定し、機材予約・貸出・返却・点検・保守停止・影響のある予約の代替割当・履歴復元を一つのローカルアプリに統合します。サンプルはすべて架空です。

**検証状況：** Python 3.12.16でバックエンド・独立オラクル・HTTP検証済み。実Chromiumは開発環境のブラウザ実行ファイル欠落で未実施。先行CI (run 52280889629) では配布・バックエンドゲートと実Chromium 151起動に成功した後、引渡し候補2件の選択が曖昧で試験が停止しました。今回の修正版は対象予約IDを明示し状態確認を強化。全CI結果は未確認です。正式版・実運用認定ではありません。

## ダウンロードと起動

1. [GearTurnaround-v0.1.0.zip](GearTurnaround-v0.1.0.zip) をダウンロード
2. 新しいフォルダに展開。**展開後のGearTurnaroundフォルダ内**で、Python 3.11以上を使って次を実行

```sh
python -m gear.server --db gear-turnaround.sqlite3 --port 8777
```

3. ブラウザで http://127.0.0.1:8777 を開く。初期デモは架空。実行時に外部通信・アカウント・課金は不要です。

リポジトリ全体を取得した場合は、ルートから下記の手順でZIPの照合と展開を行えます。

```sh
python verify_bundle.py GearTurnaround-v0.1.0.zip SHA256SUMS --extract gear-extracted
cd gear-extracted/GearTurnaround
python -m gear.server --db gear-turnaround.sqlite3 --port 8777
```

展開先には存在しないフォルダ名を指定してください。外部 [SHA-256照合ファイル](SHA256SUMS) とZIP内部の全ファイルmanifestを検証します。これは内容不整合を検出するもので、暗号学的な配布元証明ではありません。

## デモ手順

- 運用ダッシュボード：CAM-Aの延滞と影響予約を確認
- 影響・代替案：小規模な厳密探索で代替案を比較、明示確定
- 引渡し・返却：通常/破損返却後の点検、最短準備時間を記録
- 履歴・バックアップ：全イベント再計算を検証、JSON/CSV出力、別台帳へ復元・過去revisionから分岐

詳細な日英README、設計書、サンプル、試験コードはZIP内にあります（`README.md`、`README.ja.md`、`docs/ARCHITECTURE.md`、`docs/VERIFICATION.md`）。

既存のSnipe-IT、ERPNextにも資産履歴・貸出・保守機能があります。本作は小規模機材プールの単一オペレーターに焦点を当て、ローカルでの代替案確認と履歴の非破壊復元を重視したものです。物理的安全性・市場需要・複数ユーザー向け認証の保証はしません。

## 検証

[CI workflow](.github/workflows/verify.yml) はZIP外部SHA、全member manifest、改変拒否の試験、展開後のアプリ側manifest、独立探索oracle・HTTP・JavaScript構文と実Playwright Chromiumを順に検証します。

[MITライセンス](LICENSE)。
