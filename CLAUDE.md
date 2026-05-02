# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A fully self-contained Puyo Puyo puzzle game — single HTML file (`index.html`), no build step, no dependencies. Open directly in any browser.

## Running the game

```
# Just open in browser — no server required
start index.html

# Or with a local server (avoids some CORS quirks if you add assets later)
python -m http.server 8080
```

## Architecture

Everything lives in `index.html` (~1000 lines), structured as three sections:

1. **`<style>`** — All CSS using custom properties (`--cell`, `--bg-deep`, color vars, etc.). Glassmorphism aesthetic: `backdrop-filter`, `radial-gradient` backgrounds, `box-shadow` glows.

2. **`<canvas id="gameCanvas">`** — The board is drawn entirely via Canvas 2D API. No DOM elements represent individual cells.

3. **`<script>`** — Single IIFE containing:
   - **Constants**: `COLS=6`, `ROWS=13`, color palette, scoring tables (`CHAIN_POWER`, `COLOR_BONUS`, `GROUP_BONUS`)
   - **State object** (`state`): board 2D array, current/next piece, score, level, animations, game phase
   - **Game loop** (`gameLoop` via `requestAnimationFrame`): `update(dt)` → `render()`
   - **`update(dt)`**: handles piece fall gravity, lock delay, input queue
   - **`resolveChains()`**: recursive chain resolution — BFS flood-fill group detection → pop groups of 4+ → apply gravity → repeat until stable
   - **`render()`**: clears canvas, draws board cells, active piece, ghost piece, particles, chain text overlay
   - **Input**: `document.addEventListener('keydown')` queues moves; processed in `update()`

## Key functions

| Function | What it does |
|---|---|
| `spawnPiece()` | Creates next falling pair, checks game-over condition |
| `resolveChains()` | Full chain resolution loop (BFS → pop → gravity → repeat) |
| `floodFill(x,y,color)` | BFS returning all connected same-color cells |
| `applyGravity()` | Drops floating Puyos after pops |
| `drawPuyo(ctx,x,y,color,connections)` | Renders one Puyo: radial gradient + specular + eyes + blob bridges |
| `emitParticles(cx,cy,color)` | Spawns burst particles on pop |
| `calcScore(chainCount,groups)` | Standard Puyo Puyo scoring formula |

## Game state shape

```js
state = {
  board: number[][],        // 0=empty, 1-4=color index
  piece: { x, y, cells: [{dx,dy,color}] },
  nextColors: [c1, c2],
  score: number,
  displayScore: number,     // animated roll-up target
  level: number,
  poppedCount: number,
  phase: 'playing'|'resolving'|'gameover'|'paused',
  particles: [...],
  chainAnim: { text, alpha, scale },
  chainCount: number,       // current chain depth
  locked: boolean,          // input blocked during resolution
}
```

## Rendering pipeline

Each frame: clear → draw board cells (call `drawPuyo` per occupied cell, passing a 4-bit `connections` bitmask for blob bridges) → draw ghost piece (alpha 0.25) → draw active piece → draw particles → draw chain text overlay → animate `displayScore` toward `score`.

## Scoring

Chain score = `(main * chainPower * colorBonus * groupBonus)` where each table is indexed to the chain/group count, matching the classic Puyo Puyo Tsu formula. Score rolls up smoothly via `displayScore += (score - displayScore) * 0.15` each frame.

---

## 要件定義

### 1. プロダクト概要

| 項目 | 内容 |
|---|---|
| 名称 | Puyo Puyo（ぷよぷよ） |
| 形態 | シングルHTMLファイル、依存なし、ビルド不要 |
| 対象プラットフォーム | デスクトップブラウザ（Chrome / Firefox / Edge / Safari） |
| 操作方式 | キーボードのみ |

---

### 2. ゲームルール仕様

#### 2-1. フィールド

- **盤面サイズ**: 6列 × 13行（最上段1行はスポーン用の隠し行）
- **セル状態**: 空 (`null`) または `{ color: string }` のいずれか

#### 2-2. ぷよ色

4色のみ使用する。

| 識別子 | 表示色 |
|---|---|
| `red` | #ff4757 |
| `green` | #2ed573 |
| `blue` | #1e90ff |
| `yellow` | #ffa502 |

#### 2-3. ピース（落下ペア）

- 2個のぷよ（ピボット + サテライト）が1組として落下する
- 各ぷよの色はランダムに独立して決定する
- スポーン位置: ピボット `(row=1, col=2)`、サテライト `(row=0, col=2)`（初期向き: 北）
- ネクストピースを1組先読み表示する

#### 2-4. 操作

| 操作 | キー |
|---|---|
| 左移動 | `←` |
| 右移動 | `→` |
| 時計回り回転 | `↑` / `Z` |
| 反時計回り回転 | `X` |
| ソフトドロップ | `↓` |
| ハードドロップ | `Space` |
| ポーズ／再開 | `P` / `Esc` |

- 回転時にフィールド外に出る場合はウォールキックを試みる（左右1セルずつ）
- チェーン解消中はすべての入力を受け付けない

#### 2-5. 落下・設置

- ピースは `dropInterval`（ms）ごとに1行自動落下する
- 落下先にピースが置けない場合、即座に設置（ロック）してチェーン解消フェーズへ移行する

#### 2-6. チェーン解消

解消フェーズは以下のループを `RESOLVE_DELAY = 220ms` 間隔で繰り返す:

1. **重力適用** — 浮いているぷよを最下段まで落とす
2. **グループ検索** — BFS flood-fill で同色の連結グループを列挙する
3. **ポップ** — 4個以上のグループを消去してスコアを加算する（グループがなければ解消終了 → 次のピースをスポーン）

#### 2-7. スコア計算式

```
得点 = 10 × 消去ぷよ数 × max(1, chainPower + colorBonus + groupBonus)
```

| テーブル | 値 |
|---|---|
| `CHAIN_POWERS` | [0, 8, 16, 32, 64, 96, 128, 160, 192, 224, 256, …] （連鎖深さでインデックス） |
| `COLOR_BONUSES` | [0, 3, 6, 12, 24] （同時消去色数 − 1 でインデックス） |
| `GROUP_BONUSES` | [0, 0, 0, 0, 0, 2, 3, 4, 5, 6, 7, 10] （グループサイズでインデックス） |

- 複数グループが同一連鎖ステップで消える場合、groupBonus は合算する
- スコアは毎フレーム `displayScore` を実スコアへ向けてロールアップ表示する

#### 2-8. レベルシステム

- 累計消去ぷよ数が **20個増えるごとに** レベルが1上がる（最大レベル15）
- レベルが上がると `dropInterval` が短縮される

```
LEVEL_SPEEDS（ms）= [800, 700, 600, 500, 430, 360, 300, 250, 200, 160, 130, 100, 80, 65, 50]
```

#### 2-9. ゲームオーバー

- 新しいピースのスポーン位置（`row=0`〜`1`, `col=2`）がすでに埋まっている場合にゲームオーバーとなる
- ベストスコアは `localStorage`（キー: `ppBest`）に保存する

---

### 3. 機能要件

#### 3-1. ゲーム状態管理

| 状態 | 説明 |
|---|---|
| `title` | タイトル画面（スタート待ち） |
| `playing` | ピース落下中（入力受付） |
| `chain-resolving` | チェーン解消処理中（入力ブロック） |
| `paused` | ポーズ中（直前の状態を `prevState` に保持） |
| `game-over` | ゲームオーバー（リスタート待ち） |

#### 3-2. HUD表示

- スコア（アニメーション付きロールアップ、更新時に黄色フラッシュ）
- レベル + プログレスバー（次レベルまでの進捗）
- 累計チェーン数
- 累計グループ消去数
- ネクストピース（36px セルで2個縦並び）
- ベストスコア（localStorage から復元）

#### 3-3. 視覚・演出

| 要素 | 仕様 |
|---|---|
| ぷよ描画 | radial gradient + スペキュラハイライト + 目 + 隣接同色ブロブ接続 |
| ゴーストピース | 透明度 0.22 で落下予測位置を表示 |
| 同色ペアブリッジ | ペアの2個が同色の場合、線で接続して塊感を演出 |
| パーティクル | ポップ時に各セルから10個放出、重力・フェードアウト |
| チェーンアナウンス | 2連鎖以上で「Chain ×N!」をボード中央にポップアップ |
| ボードフラッシュ | ポップ時に黄色オーバーレイとボーダーグロウをアニメーション |
| 背景 | Glassmorphism（`backdrop-filter: blur`, `radial-gradient`） |

---

### 4. 非機能要件

| 項目 | 要件 |
|---|---|
| 動作環境 | デスクトップブラウザ（Canvas 2D API + localStorage が使えること） |
| フレームレート | `requestAnimationFrame` で60fps維持 |
| レスポンス | キー入力から描画反映まで1フレーム以内 |
| ファイル構成 | `index.html` 単体（外部リソース・通信なし） |
| データ永続化 | ベストスコアのみ localStorage に保存 |

---

### 5. 未実装・改善候補

| 機能 | 備考 |
|---|---|
| モバイル対応（タッチ操作） | 現状はキーボード専用 |
| ぷよの目の向き（回転方向依存） | `EYE_OFFSET` 定数が定義のみで未使用 |
| おじゃまぷよ（灰色） | 対戦モードへの拡張時に必要 |
| 2人対戦モード | おじゃまぷよ送り付けロジックが必要 |
| BGM / SE | 現状は無音 |
| アニメーション付き消去演出 | 現状はパーティクルのみで点滅なし |
| ハイスコアランキング | 現状は1件のみ保存 |
