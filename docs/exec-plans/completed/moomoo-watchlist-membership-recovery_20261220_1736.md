# Moomoo Watchlist Membership Recovery Plan 20261220_1736

## Goal

ATH整理時に `ModifyUserSecurityOp.DEL` を使用したことで他グループからも消えた銘柄所属を、変更前APIスナップショットと承認済み振り分け内容に基づいて復元する。ATHは0銘柄のまま維持する。

## Files

| Path | Action | Purpose |
|---|---|---|
| `docs/exec-plans/active/moomoo-watchlist-membership-recovery_20261220_1736.md` | CREATE then MOVE | 復旧計画。完了時に `docs/exec-plans/completed/` へ移動する |

コード、設定、テストファイルは変更しない。

## Recovery Scope

- INDEX: 3所属を復元し27銘柄へ戻す。
- Tier1 US: 12所属を復元し45銘柄へ戻す。
- Tier1 JP: 15所属を復元し83銘柄へ戻す。
- HACK: 4所属を復元し20銘柄へ戻す。
- Health: 6所属を復元し6銘柄へ戻す。
- IP: 1所属を復元し1銘柄へ戻す。
- PhycicalAI: 2所属を復元し23銘柄へ戻す。
- DRAM: 12所属を復元し15銘柄へ戻す。
- photons: 3所属を復元し33銘柄へ戻す。
- MLCC: 2所属を復元し11銘柄へ戻す。
- Power Infra: 1所属を復元し14銘柄へ戻す。
- ATHは0銘柄を維持する。

## Implementation Steps

- [x] OpenD APIで11グループの現在件数が想定どおり減少していることを確認する。
- [x] 変更前スナップショットと承認済み追加内容に基づき、欠落61所属だけを `ADD` で復元する。
- [x] API制限を避けるため10回未満のバッチに分ける。
- [x] 全11グループの件数と対象コードを再取得して検証する。
- [x] ATHが0件のままであることを確認する。
- [x] 今後のグループ単独削除には `MOVE_OUT` を使うことを実行結果へ記録する。
- [x] 本計画を `docs/exec-plans/completed/` へ移動する。
- [x] 完了計画をコミットし、mainへSSHプッシュする。

## Risks and Safeguards

- 復元は `ADD` のみを使用し、削除操作は行わない。
- 対象コードが既に存在する場合は追加をスキップする。
- 件数だけでなく対象コード集合で検証する。
- 売買・注文・口座操作は行わない。
- 既存の未追跡 `artifacts/local-screener-20261215/` には触れない。

## Out of Scope

- 復元対象以外のリスト編集。
- テーマ候補銘柄の新規追加。
- リスト名の変更。

## Execution Results

- `DEL` は自選銘柄全体からの削除、`MOVE_OUT` は指定グループからのみの削除であることをSDK定義とprotoコメントで確認した。
- 欠落61所属を11グループへ `ADD` で復元した。
- 復元後件数: INDEX 27、Tier1 US 45、Tier1 JP 83、HACK 20、Health 6、IP 1、PhycicalAI 23、DRAM 15、photons 33、MLCC 11、Power Infra 14。
- 各グループで復元対象コードが存在することをAPIで検証した。
- ATHは0銘柄のまま維持した。
