# Moomoo Theme Watchlist First Wave Plan 20261220_1806

## Goal

OpenD APIを使い、承認済みの代表27銘柄をHACK、Health、Nuclear&Quan、IP、PhycicalAIへ追加し、各リストの所属を検証する。

## Files

| Path | Action | Purpose |
|---|---|---|
| `docs/exec-plans/active/moomoo-theme-watchlist-first-wave_20261220_1806.md` | CREATE then MOVE | 実行計画。完了時に `docs/exec-plans/completed/` へ移動する |

コード、設定、テストファイルは変更しない。

## Additions

### HACK

- `US.CSCO`
- `US.S`

### Health

- `US.XLV`
- `US.ILMN`
- `US.DXCM`
- `US.NTRA`
- `US.TMO`

### Nuclear&Quan

- `US.QTUM`
- `US.QBTS`
- `US.QUBT`
- `US.URA`
- `US.CCJ`
- `US.BWXT`

### IP

- `US.DIS`
- `JP.7974`
- `JP.9766`
- `JP.9697`
- `JP.8136`
- `JP.6758`
- `US.TTWO`
- `US.RBLX`

### PhycicalAI

- `US.BOTZ`
- `US.ISRG`
- `US.NVDA`
- `JP.6861`
- `JP.6273`
- `JP.6383`

## ATH Group Constraint

- ATHはAPIで0銘柄であることを再確認する。
- OpenD SDKと公式仕様にはカスタムグループ自体を削除するAPIが存在しないため、ATHグループは空のまま残す。
- ユーザー指定によりGUIは使わない。

## Implementation Steps

- [x] 5グループの現在件数とATH 0件をAPIで再確認する。
- [x] 候補27コードがOpenDで存在することを再確認する。
- [x] 各グループで既存所属を除外し、欠落分だけ `ADD` する。
- [x] 10回/30秒の制限を超えないようバッチを分ける。
- [x] 5グループを再取得し、27コードすべての所属を確認する。
- [x] ATHが0件のままであることを確認する。
- [x] 本計画を `docs/exec-plans/completed/` へ移動する。
- [x] 完了計画をコミットし、mainへSSHプッシュする。

## Validation

- `get_user_security(group_name)` で追加前後の件数と対象コードを確認する。
- `get_stock_basicinfo()` で追加対象コードの存在を確認する。
- `get_user_security("ATH")` で0件を確認する。
- `git diff --check` と `git status --short --branch` を確認する。

## Risks and Safeguards

- 追加には `ADD` だけを使用し、`DEL` と `MOVE_OUT` は使用しない。
- 既に所属しているコードは追加をスキップする。
- 株式・ETF以外の注文、売買、口座操作は行わない。
- 既存の未追跡 `artifacts/local-screener-20261215/` には触れない。

## Out of Scope

- GUIによるATHグループ削除。
- 第二陣候補の追加。
- 既存銘柄の削除や並べ替え。

## Execution Results

- HACK: 2銘柄を追加し、合計22銘柄を確認。
- Health: 5銘柄を追加し、合計11銘柄を確認。
- Nuclear&Quan: 6銘柄を追加し、合計17銘柄を確認。
- IP: 8銘柄を追加し、合計9銘柄を確認。
- PhycicalAI: 6銘柄を追加し、合計29銘柄を確認。
- 追加対象27コードすべてを各グループで確認した。
- ATHは0銘柄を維持した。
- OpenD SDKと公式APIにはカスタムグループ削除操作がないため、ATHグループ自体は空のまま残した。
