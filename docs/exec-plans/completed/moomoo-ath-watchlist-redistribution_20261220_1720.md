# Moomoo ATH Watchlist Redistribution Plan 20261220_1720

## Goal

Moomoo OpenD API を使い、ATH の54銘柄を既存カスタムリストへ整理し、完了時に ATH を空にする。

## Files

| Path | Action | Purpose |
|---|---|---|
| `docs/exec-plans/active/moomoo-ath-watchlist-redistribution_20261220_1720.md` | CREATE then MOVE | 本計画。完了時に `docs/exec-plans/completed/` へ移動する |

コード、設定、テストファイルは変更しない。Moomoo のウォッチリスト状態だけを OpenD API 経由で変更する。

## Scope and Expected Impact

- OpenD `127.0.0.1:11111` の `modify_user_security()` を使用する。
- 既に別リストへ登録済みの38銘柄は、他リストを変更せず ATH から削除する。
- 未振り分け16銘柄は、指定先への追加成功を確認してから ATH から削除する。
- 最終状態として ATH を0銘柄にする。
- 既存リスト内の銘柄削除、グループ名変更、新規グループ作成は行わない。

## Redistribution

### Health

- `US.CNC`
- `US.RPRX`
- `US.HUM`
- `US.UNH`
- `US.ABBV`
- `US.LLY`

### PhycicalAI

- `JP.593A`
- `JP.278A`

### DRAM

- `JP.6862`
- `SH.688825`

### Tier1 US

- `US.SNOW`

### Tier1 JP

- `JP.6890`
- `JP.3697`
- `JP.6532`
- `JP.3436`

### IP

- `JP.7832`

## Implementation Steps

- [x] OpenD API で ATH が現在54銘柄であることと、各追加先グループが存在することを再確認する。
- [x] 16銘柄を上記の指定先へ追加する。API制限を避けるためグループ単位で実行する。
- [x] 各追加先を `get_user_security()` で再取得し、対象銘柄がすべて存在することを確認する。
- [x] ATH の現在の全銘柄を再取得し、その全件を ATH から削除する。
- [x] `get_user_security("ATH")` が0件であることを確認する。
- [x] 追加先6グループの件数と追加対象を再確認し、意図しない削除がないことをレビューする。
- [x] 本計画を `docs/exec-plans/completed/` へ移動する。
- [x] 完了計画だけを Conventional Commit でコミットし、main をSSHでプッシュする。

## Validation

- OpenD API の `get_user_security_group()` で対象グループの存在を確認する。
- OpenD API の `get_user_security(group_name)` で追加対象16銘柄の所属を確認する。
- OpenD API の `get_user_security("ATH")` で0件を確認する。
- `git diff --check` で計画ファイルの差分を確認する。
- `git status --short --branch` で無関係な既存変更が混入していないことを確認する。

## Risks and Safeguards

- 追加前にATHから削除すると銘柄が失われるため、必ず追加検証後に削除する。
- OpenDのリクエスト制限を避けるため、グループ単位で間隔を空けて実行する。
- 既に追加先に存在する銘柄は重複登録せず、存在確認を成功として扱う。
- `artifacts/local-screener-20261215/` は既存の未追跡ファイルであり、触れず、コミットしない。

## Out of Scope

- ATH以外の既存銘柄の削除や並べ替え。
- リスト名の綴り修正（`PhycicalAI` を含む）。
- 銘柄の投資判断、売買、注文操作。
- Moomoo GUIによる確認・変更。

## Execution Results

- ATH: 54銘柄から0銘柄へ変更。
- Health: 6銘柄を追加し、合計6銘柄を確認。
- PhycicalAI: 2銘柄を追加し、合計23銘柄を確認。
- DRAM: 2銘柄を追加し、合計15銘柄を確認。
- Tier1 US: `US.SNOW` を追加し、合計45銘柄を確認。
- Tier1 JP: 4銘柄を追加し、合計83銘柄を確認。
- IP: `JP.7832` を追加し、合計1銘柄を確認。
- 最初の検証中にOpenDの30秒あたり10回制限へ到達したため、その時点ではATHを削除せず、制限解除後に全追加先を再検証してから削除した。
