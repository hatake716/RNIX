# RNIX — Rust 製 Nix / NixOS ビルドシステム

## 概要

**RNIX** は、C++ 製 Nix / NixOS ビルドシステムを **100% 互換** を目標に Rust で全面再実装したプロジェクトです。  
Rust 製 Nix 実装である **Snix**（commit `995d39be5d902a49b74d8cf3cbac4354df4c516e`）をベースとし、上流 Snix で不足・未実装だった以下の要素を体系的に補完・修正しています。

- **評価器の完全互換化**: RFC 148 パイプ演算子（`|>` / `<|`）、`rec { __overrides = ...; }`、Nix 2.x 組み込み関数群、`builtins.nixPath`、`scopedImport`、循環表示 `«repeated»`、`//`・`removeAttrs`・`intersectAttrs` での属性位置（`unsafeGetAttrPos`）保持、文字列パス正規化による C++ Nix との `.drvPath` 1:1 一致等を網羅。
- **Nix Flakes v7 エンジン**: `flake.lock` v7 読み書き、推移的 sub-flake ロックと到達不能ノード GC、推移的 `follows`、Flake レジストリ、`--override-input` / `--update-input`、installable（`flake#attr^outputs`）、ストア高速パス＋直接ディスク参照（Zero-RAM 読み込み）、Git / 複数 substituter トポロジカルクロージャ・署名付きバイナリキャッシュフェッチャをネイティブ実装。
- **ポータブルな Linux サンドボックスビルダー & スケジューラ**: `bubblewrap`（0.9+ / 非特権コンテナ対応・FUSE 不要）による実ビルド実行、FOD ハッシュ検証、`outputChecks`、`passAsFile`、`--check` 決定性検証、組み込みビルダー（`builtin:fetchurl`, `builtin:unpack-channel`, `builtin:buildenv`）を搭載。
- **C++ Nix 1:1 互換ローカルストア & SQLite DB**: `/nix/var/nix/db/db.sqlite`（スキーマ v10）、フル `nix.conf` パーサ、プロファイル世代管理・ロールバック、ハードリンク最適化、マーク＆スイープ GC、NAR 整合性検証、root 実行時 `ro` `/nix/store` のプライベートマウント名前空間再マウントを実装。
- **Nix Daemon プロトコル 1.37（サーバー＋クライアント両対応）**: 上流のワイヤープロトコル不整合（`QueryPathFromHashPart` Op 29・`NarHash`/`Outputs`・生ファイル/`CAHash::Flat` 送受信）を修正し、Unix ドメインソケット／`--stdio` 待受および非特権ユーザー向け `DaemonClient` / `DaemonPathInfoService` を実装。
- **15 種のドロップイン CLI + `nixos-rebuild`**: 単一マルチコールバイナリ `rnix` から `nix`, `nix-build`, `nix-instantiate`, `nix-store`, `nix-daemon`, `nixos-rebuild`（`--store-path`・終了コード伝播対応）, `nixos-option`, `nixos-version` 等をそのまま置換利用可能（`nix-build '{}'` 等の `getDerivations` 互換を含む）。

---

## アーキテクチャ構成

| レイヤー | クレート | 主な機能・互換性強化点 |
| :--- | :--- | :--- |
| **Nix 評価器** | `snix/eval` | 厳格／遅延評価、RFC 148 パイプ演算子（`\|>`, `<\|`）、`rec { __overrides = ...; }`、`builtins.nixPath`、`scopedImport`、`fromTOML` 日時対応、遅延 `replaceStrings`、`genericClosure` キー比較、循環参照 `«repeated»`、`//`/`removeAttrs`/`intersectAttrs` での属性位置保持（`unsafeGetAttrPos`）、文字列パス正規化、Nix 2.x 組み込み関数（`NixVersion = "2.28.0-rnix"` 等）、Flake 用ライブ VM コンパイル（`VMRequest::CompileExpr`） |
| **フェッチャ & Flakes v7** | `snix/glue`, `snix/build-glue` | Flakes v7 エンジン（`flake.lock` v7・再帰的サブフレームロック＆不要ノード GC・推移的 `follows`）、`builtins.{fetchGit, fetchMercurial, parseFlakeRef, flakeRefToString, fetchTree, fetchClosure, getFlake}`、`/__corepkgs__/*.nix`、Ed25519 署名検証、ストア高速パス＋直接ディスク `StdIO` 参照、複数 substituter トポロジカル取得 |
| **ビルドスケジューラ & サンドボックス** | `snix/build`, `snix/build-glue` | `LocalBwrapBuildService`（`bwrap 0.9+` / 非特権コンテナ対応・FUSE 不要）、FOD flat/recursive ハッシュ検証（MD5/SHA1/SHA256/SHA512）、`outputChecks`（`allowedReferences`, `disallowedReferences`, `allowedRequisites`, `disallowedRequisites`, `maxSize`, `maxClosureSize`）、`passAsFile`、`impureEnvVars`、`--check` 決定性検証、バイナリキャッシュ置換、ネイティブ組み込みビルダー（`builtin:fetchurl`, `builtin:unpack-channel`, `builtin:buildenv`） |
| **ローカルストア & SQLite DB** | `snix/local-store` (`rnix-local-store`) | C++ Nix スキーマ v10 互換 `db.sqlite`（`ValidPaths`, `Refs`, `DerivationOutputs`, `Realisations`）、フル `nix.conf` パーサ、プロファイル世代管理・ハードリンク最適化・GC ルート・NAR 整合性検証、root 時 `ro` `/nix/store` のプライベートマウント名前空間再マウント |
| **Nix Daemon (Protocol 1.37)** | `snix/nix-compat`, `snix/nix-daemon` | プロトコル 1.37 全主要操作（`BuildPaths`, `BuildPathsWithResults`, `BuildDerivation`, `QueryMissing`, `QueryDerivationOutputMap`, `QueryPathFromHashPart`, `QueryValidPaths`, `AddToStore`, `AddTextToStore`, `CollectGarbage`, `OptimiseStore`, `VerifyStore`, `AddSignatures`, `AddPermRoot`, `RegisterDrvOutput`, `QueryRealisation` 等）、Unix ソケット & `--stdio` 待受、C++ Nix 2.35+ 互換ワイヤー整合 |
| **マルチコール CLI & NixOS** | `snix/cli/rnix` (`rnix`) | `argv[0]` 自動振り分け＋15 コマンド統合バイナリ、`DaemonClient`/`DaemonPathInfoService` による非特権ソケット経由ビルド、`nix-build '{}'` 等 `getDerivations` 互換、`nixos-rebuild --store-path`・終了コード伝播、`--no-net` |

---

## ビルド・インストール方法

### 動作要件（Linux）
- Rust ツールチェーン（`rustc` / `cargo` >= 1.95）
- `protoc`（Protocol Buffers コンパイラ）、`libsqlite3-dev`、`libfuse3-dev`
- `bubblewrap`（`bwrap`）および `busybox`（または `/bin/sh`）
- 任意: 高速リンク用 `mold`

### `rnix` バイナリのビルド
```bash
cd snix
cargo build --release -p rnix-cli
```

### ドロップイン・シンボリックリンクの一括配置
全 15 コマンド（`nix`, `nix-build`, `nix-instantiate`, `nix-store`, `nix-daemon`, `nixos-rebuild` 等）のシンボリックリンクを `PATH` 上のディレクトリへ作成します。
```bash
./snix/target/release/rnix install-symlinks /usr/local/bin
```

---

## 使用例

```bash
# Nix Flakes のロック・検査・評価・ビルド・実行
nix flake lock
nix flake metadata --json
nix flake show --json
nix eval .#greeting --raw
nix build .#default --print-out-paths
nix run .#default

# クラシック Nix CLI ワークフロー
nix-instantiate default.nix
nix-build default.nix -A myPkg
nix-store -q --requisites ./result

# バイナリキャッシュ鍵生成・署名・コピー・署名検証付き置換
nix-store --generate-binary-cache-key my-cache-1 cache.sec cache.pub
nix store sign -k cache.sec /nix/store/...
nix copy --to file:///tmp/my-cache /nix/store/...

# NixOS システム再構築・世代管理・ロールバック
nixos-rebuild build --flake /etc/nixos#my-host
nixos-rebuild switch --flake /etc/nixos#my-host --install-bootloader
nixos-rebuild list-generations --json
nixos-rebuild switch --rollback

# Nix Daemon (プロトコル 1.37) 起動
nix-daemon --listen /nix/var/nix/daemon-socket/socket
```

---

## テストの実行

```bash
cd snix
cargo test -p snix-eval -p snix-glue -p snix-build -p snix-build-glue \
  -p rnix-local-store -p nix-daemon -p rnix-cli
cargo test -p nix-compat --features daemon
```

全 2,286 件のユニット・結合・E2E・doctest が成功することを確認済みです（`snix-eval`、`snix-glue`、`snix-build`、`snix-build-glue` 実 `bwrap` ビルド、`rnix-local-store`、`nix-daemon` 1.37 往復、`rnix-cli` E2E、上流 `eval-okay-autoargs.nix`、`nix-compat --features daemon`、および全 26 クレートの `cargo check --workspace`）。

> **注記**: 実運用 NixOS マシン上での完全な上流 `nixpkgs` / `nixos` 評価および systemd・ブートローダの実切替検証には、`nixpkgs` チェックアウトと実 NixOS 環境が必要です。

---

## 出典・ライセンス

本プロジェクトは **Snix**（commit `995d39be5d902a49b74d8cf3cbac4354df4c516e`）をベースに構築されています。  
ライセンスは **GNU General Public License v3.0** です。詳細は [`LICENSE`](LICENSE) および [`PROVENANCE.md`](PROVENANCE.md) を参照してください。