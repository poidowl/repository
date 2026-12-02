# repository

> ヒトがプログラミングやコードを書いていた時代はいざ知らず、LLM がコードもドキュメントも次々書き込む今の時代に、リポジトリがどんな状態であるべきかの見本であり続ける。
>
> このリポジトリ自体が成果物。ゆえにリポジトリ名が `repository`。
>
> リポジトリ of the リポジトリ、by the リポジトリ、for the リポジトリ。

## 原則

1. **姿で語る** — 説明書を積まず、最小構成と実測の数字そのもので見本を示す。
2. **自らを最初に縛る** — このリポジトリ自身が [keeper.py](keeper.py) の天井（[keeper_budget.json](keeper_budget.json)）を常に満たし、テストのたびに自分で自分を検問する。
3. **診て処方し、壊さない** — [keeper.py](keeper.py) は読み取り専用。直すのは対象リポジトリの大工の仕事。
4. **同じ物差し、ゼロ依存** — Python / JS / MJS / TS / HTML / Rust を共通の指標で測り、未対応のコード言語は「Unmeasured」として明示する。Python 標準ライブラリのみ。

## コマンド

```bash
# 1. 診断（循環依存・隠れ読み込み・sys.path・重複・docs内コード・肥大ディレクトリ・接尾辞増殖・巨大ファイル/関数）
python3 keeper.py diagnose /path/to/repo
python3 keeper.py diagnose /path/to/repo --json

# 2. 処方（切断すると輪っかが最もほどける import 辺の順位・重複の正本候補）
python3 keeper.py prescribe /path/to/repo --top 10

# 3. 予防（現状の数値を天井として保存し、悪化したら exit 1 で止める）
python3 keeper.py budget init /path/to/repo -o /path/to/repo/keeper_budget.json
python3 keeper.py budget check /path/to/repo -b /path/to/repo/keeper_budget.json

# 改善後に天井を下げる（ratchet）。既存の悪い値を下げたい時は budget JSON の天井を目標値に書き換える
python3 keeper.py budget init /path/to/repo -o /path/to/repo/keeper_budget.json --ratchet
```

## 相手リポジトリへの導入

`keeper.py` と `keeper_budget.json` を置いて 1 行呼ぶだけ。

- **GitHub Actions がある場合**：
  ```yaml
  - run: python3 keeper.py budget check .
  ```
- **CI が無く、ローカル出荷スクリプトや git hook で止めている場合**（例：`verify_before_push.sh` や `.git/hooks/pre-push` に追記）：
  ```bash
  python3 keeper.py budget check . || exit 1
  ```

## 標本資料

- [samples/kai.md](samples/kai.md) — ヒト記述 **0 行**の純粋 LLM リポジトリ（`poidowl/kai`、追跡 `3,149` ファイル）の実測値と 6 病理。

## テスト（セルフ検問を含む）

```bash
python3 -m unittest -v test_keeper.py
```
