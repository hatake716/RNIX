# RNIX — Rust 製 Nix / NixOS ビルドシステム

`nix (RNIX) 2.28.0-rnix`

**RNIX** は、C++ 製 Nix / NixOS ビルドシステムとの **100% 互換** を目標に Rust で全面再実装したビルドシステム＆ツールチェーンです。  
Rust 製 Nix 実装である **Snix**（commit `995d39be5d902a49b74d8cf3cbac4354df4c516e`）をベースに、評価器・Flakes v7・`bubblewrap` サンドボックスビルダー・SQLite スキーマ v10 ローカルストア・Nix Daemon プロトコル 1.37・マルチコール CLI・`nixos-rebuild` を単一バイナリ `rnix` へ統合しています。

実運用 NixOS 環境（`nixos-unstable` / Ringo OS）上でシステムの `nix` / `nix-daemon`（systemd ソケットアクティベーション対応）/ `nixos-rebuild` として稼働しており、C++ Nix `2.35.6+1` との `.drvPath` 1:1 一致、`nix flake check --no-build` における 65/65 `.drv` 完全一致、および 8 GB 物理 RAM 機を想定した省メモリビルド・並列ダウンロードを実現しています。

---

## 主な特徴

- **評価器の完全互換化**: RFC 148 パイプ演算子（`|>` / `<|`）、`rec { __overrides = ...; }`、`builtins.nixPath`、`scopedImport`、循環表示 `«repeated»`、`seq` / `deepSeq` / `trace` の左→右評価順、`//`・`removeAttrs`・`intersectAttrs` での属性位置（`unsafeGetAttrPos`）保持、文字列パス正規化による C++ Nix との `.drvPath` 1:1 一致を実現。
- **Nix Flakes v7 & `nix flake check` 完全対応**: `flake.lock` v7 読み書き、再帰的 sub-flake ロックと到達不能ノード GC、推移的 `follows`、Flake レジストリ、`--override-input` / `--update-input`、`flake#attr^outputs`、および分離ワーカー・RSS リサイクル・`eval-cache` 付き `nix flake check` を実装。
- **8 GB RAM 実機向け省メモリビルド & ゼロコピー `bubblewrap`**: メタデータ分離（`PathMetadata`）、ローカルストア入力の `--ro-bind` / `--symlink` 直結マウント（FUSE 不要）、`bwrap --args <fd>` による `E2BIG` 回避、ディスク直結ストリーミング NAR I/O、原子的 `rename(2)` コミット、評価後メモリ解放（`release_eval_memory()`）、`epoll` によるクライアント切断時即座キャンセルを搭載。
- **並列スケジューラ & 高速 Substituter**: `BuildScheduler` による要求出力限定・`drv_cache`・`SingleFlight` 重複排除・`max-jobs` 並列ビルドと、並列 `.narinfo` BFS（最大 16 並列）・正/負キャッシュ（最大 65,536 件）・並列 NAR ダウンロード（最大 8 並列）・Ed25519 署名検証付き複数 substituter トポロジカル取得を実装。
- **C++ Nix 1:1 互換ローカルストア & SQLite DB**: `/nix/var/nix/db/db.sqlite`（スキーマ v10）、ハッシュ部範囲検索・バッチクエリ、フル `nix.conf` パーサ、プロファイル世代管理・ロールバック、ハードリンク最適化（`optimise`）、マーク＆スイープ GC、NAR 整合性検証、root 実行時の `ro` `/nix/store` プライベートマウント名前空間再マウントに対応。
- **Nix Daemon プロトコル 1.37（サーバー＋クライアント両対応）**: `DAEMON_MAX_WIRE_BUF_SIZE = 64 MiB` による大規模 `.drv` / `builtins.toFile` 転送、C++ Nix 2.35+ 互換のワイヤー形式（`QueryPathFromHashPart` Op 29・framed `AddToStore`・`NarHash` / `Outputs` 等）、Unix ソケット（systemd fd 3 継承対応）/`--stdio` 待受、非特権ユーザー向け `DaemonClient` / `DaemonPathInfoService`（非ローカルディスク構成向け `Operation::NarFromPath` フォールバック付き）を実装。
- **C++ Nix ハッシュ完全互換 & 自動差分テスト（`rnix_cpp_hash_diff`）**: 参照集合の型レベル `BTreeSet` 強制ソート＋`:self` 分離、`S_IXUSR` (`0o100`) 単一 NAR シリアライザ統一、論理 `store_dir`（`NIX_STORE_DIR` / `store-dir` / `--store local?root=...&store=...`）全面貫通、Floating CA / Impure / Deferred / `text` / `git` 出力、ATerm・`toJSON`/`toXML` 浮動小数点形式整合、`nix-daemon` / CLI の全 16 項目ハッシュ互換修正を完了し、C++ Nix `2.31.2` 対照の 14 項目差分テストで一致を検証済み。
- **15 種のドロップイン CLI + `nixos-rebuild`**: 単一マルチコールバイナリ `rnix` から `nix`, `nix-build`, `nix-instantiate`, `nix-store`, `nix-daemon`, `nixos-rebuild` 等を `argv[0]` 自動振り分けでそのまま置換可能。

---

## アーキテクチャ構成

| レイヤー | クレート | 主な機能・互換性強化点 |
| :--- | :--- | :--- |
| **Nix 評価器** | `snix/eval`, `snix/eval/builtin-macros` | 厳格／遅延評価、RFC 148 パイプ演算子（`\|>` / `<\|`）、`rec { __overrides = ...; }`、`builtins.nixPath`、`scopedImport`、`fromTOML` 日時対応、遅延 `replaceStrings`、`genericClosure` キー比較、循環参照 `«repeated»`、`seq` / `deepSeq` / `trace` の第 2 引数 `#[lazy]` による左→右評価順、`NixAttrs::update` 対称化・共有マップ複製修正、`//`・`removeAttrs`・`intersectAttrs` での `unsafeGetAttrPos` 属性位置保持、`hashString` コンテキスト許容・`appendContext` 未コンテキスト文字列対応・`convertHash` `"base32"`・`toJSON` (`NlohmannCompactFormatter`)／`toXML` (`%.6g`) 浮動小数点形式整合、Nix 2.x 組み込み関数（`builtins.nixVersion = "2.28.0-rnix"`）、Flake 用ライブ VM コンパイル（`VMRequest::CompileExpr`） |
| **フェッチャ & Flakes v7** | `snix/glue`, `snix/build-glue` | Flakes v7 エンジン（`flake.lock` v7・再帰的 sub-flake ロックと到達不能ノード GC・推移的 `follows`・Flake レジストリ）、`builtins.{fetchGit, fetchMercurial, parseFlakeRef, flakeRefToString, fetchTree, fetchClosure, getFlake}`、`/__corepkgs__/*.nix`、直ディスク `builtins.path` / `filterSource` / `toFile`（参照 `BTreeSet` ソート・単一実行ファイル `0o100`・ルート symlink 解決・CA/Impure/Deferred/`text`/`git`・`DrvDeep` 推移的クロージャ・`outputHash = ""` FOD・文字列 `outputs`）、`fetchTree { type = "file"; narHash }` の `CAHash::Nar` 整合、dirty Git `ls-files -z` 生バイト走査・tar ハードリンク/複数トップレベル対応、`flake` `drvPath` eval-cache（`--no-eval-cache` / `--refresh`）、並列 `.narinfo` BFS（16 並列）＆並列 NAR DL（8 並列）、Ed25519 署名検証付き複数 substituter トポロジカル取得 |
| **ビルドスケジューラ & サンドボックス** | `snix/build`, `snix/build-glue` | `LocalBwrapBuildService`（`bwrap` 0.9+ / 非特権ユーザー名前空間・FUSE 不要）、ローカル入力 `--ro-bind` / `--symlink` ゼロコピーマウント、`bwrap --args <fd>`、`direct_local_outputs` ディスク直接出力検証、`BuildScheduler`（要求出力限定・`drv_cache` 上限 65,536 件・`SingleFlight`・`max-jobs` 並列化・論理 `store_dir` 貫通）、FOD flat/recursive/`git` ハッシュ検証（MD5 / SHA1 / SHA256 / SHA512）、`outputChecks`（`allowedReferences`, `disallowedReferences`, `allowedRequisites`, `disallowedRequisites`, `maxSize`, `maxClosureSize`）、`passAsFile`、`impureEnvVars`、`--check` 決定性検証、ネイティブ組み込みビルダー（`builtin:fetchurl`, `builtin:unpack-channel`, `builtin:buildenv`） |
| **ローカルストア & SQLite DB** | `snix/local-store` (`rnix-local-store`), `snix/store` | C++ Nix スキーマ v10 互換 `db.sqlite`（`ValidPaths`, `Refs`, `DerivationOutputs`, `Realisations`、ハッシュ部範囲検索・バッチ `query_valid_paths_set`・単一トランザクション登録）、`PathMetadata` / `get_metadata` / `put_from_disk` によるメタデータ分離、`S_IXUSR` (`0o100`) 統一 NAR ハッシュ／シリアライザ（`write_fs_to_nar`, `compute_fs_hash`, `git_hash_path`、`add-file` 用 `DiskExtraHash::Flat` と FOD 用 `FlatFod` 分離、`GIT_*` proto）、`<store>/.rnix-builds` からの原子的 `rename(2)` コミット（`EXDEV` 回避・`0o555`/`0o444` 正規化・再帰削除時 symlink 保護）、`LocalNixStore` キャッシュ上限 128 件、論理 `store_dir`（`NIX_STORE_DIR` / `store-dir`）貫通、root 実行時 `ro` `/nix/store` プライベートマウント名前空間再マウント、フル `nix.conf` パーサ、プロファイル世代管理・ハードリンク最適化・GC・NAR 整合性検証 |
| **Nix Daemon (Protocol 1.37)** | `snix/nix-compat`, `snix/nix-daemon` | プロトコル 1.37 サーバー／クライアント両対応（`BuildPaths`, `BuildPathsWithResults`, `BuildDerivation`, `QueryMissing`, `QueryDerivationOutputMap`, `QueryPathFromHashPart` Op 29, `QueryValidPaths`, `NarFromPath` Op 38, `AddToStore` / `AddTextToStore` / `AddToStoreNar`, `CollectGarbage`, `OptimiseStore`, `VerifyStore`, `AddSignatures`, `AddPermRoot`, `RegisterDrvOutput`, `QueryRealisation` 等）、`parse_cam_str`・参照事前ソート・全アルゴリズム/`Text`/`Git`/`:self` 検証、ATerm 互換・`NixHash::Ord` nixbase32 順・論理 `store_dir` (`*_in`)、Floating CA / Impure / Deferred 出力、`DAEMON_MAX_WIRE_BUF_SIZE = 64 MiB`、Unix ソケット（systemd fd 3 ソケットアクティベーション）＆ `--stdio` 待受、`epoll` によるクライアント切断検知＆実行中リクエスト即座キャンセル |
| **マルチコール CLI & NixOS** | `snix/cli/rnix` (`rnix-cli` / `rnix`) | `mimalloc` グローバルアロケータ、`argv[0]` 自動振り分け＋15 コマンド統合バイナリ、`BrokenPipe` クリーン終了、`DaemonClient` / `DaemonPathInfoService`（`meta_cache` 4,096 件 / `cache` 64 件 / `NarFromPath` フォールバック）、`release_eval_memory()`、`nix-hash --truncate` (`compress_hash::<20>`)、`prefetch-file`/`nix-prefetch-url` Flat ハッシュ既定、`nix derivation add` トップレベル `"name"` & `"structuredAttrs"`、`--store local?root=...&store=...`、`nix key`、`nix flake check`（全出力スキーマ検査・分離ワーカー・6 GiB RSS リサイクル・eval-cache）、`getDerivations` 互換、`nixos-rebuild`（`--store-path`・終了コード伝播・`--no-net`）、C++ Nix 差分テスト（`rnix_cpp_hash_diff`） |

---

## 省メモリ・高速化設計

### 1. 8 GB RAM 実機向け省メモリビルド
- **メタデータ参照分離（`PathMetadata` / `get_metadata` / `put_from_disk`）**: `BuildScheduler`、`SnixDaemon`、`--dry-run` などの参照・検証経路では、ストアパスの実体をインメモリ `BlobEngine` / `DirectoryService` へ読み込まず、SQLite メタデータとディスク上の `.drv` のみを直接参照します。
- **ゼロコピー `bubblewrap` サンドボックス**: ローカルストアに存在する入力は FUSE やコピーを介さず `--ro-bind` / `--symlink` で直接マウントします。依存クロージャが大きい場合でも `bwrap.args` ファイル経由の `bwrap --args <fd>` により `E2BIG` を回避します。
- **ストリーミングディスク I/O & 原子的ストアコミット**: `direct_local_outputs` 有効時のビルド成果物、`Fetcher` によるバイナリキャッシュ展開、`nix store dump-path` / `--dump` / `--restore`、およびデーモン転送（`AddToStore` / `AddTextToStore` / `AddToStoreNar`）はディスク直結ストリーミング（`scan_and_hash_path` / `extract_nar_to_disk_and_hash` / `stream_disk_path_as_nar`）で処理します。ビルド作業領域を `<store>/.rnix-builds`（同一マウントポイント）に配置し、POSIX `rename(2)` でディレクトリの所有権要件（一時 `0o755` → `rename` → `epoch mtime` + `0o555`）を満たしつつ原子的・`EXDEV` なしで登録します。ステージング削除時はシンボリックリンク先へ `chmod` しないよう安全に分離しています。
- **明示的メモリ解放とキャッシュ上限**: グローバルアロケータに `mimalloc` を採用し、評価完了直後・ビルド開始前に `release_eval_memory()` で `KnownPaths` の `.drv` 保持を解放して `mi_collect(true)` を実行します。各キャッシュには上限（`LocalNixStore` ノードキャッシュ 128 件、`DaemonPathInfoService` `meta_cache` 4,096 件 / `cache` 64 件）を設けています。
- **クライアント切断時の即時キャンセル**: `nix-daemon` の Unix ソケット接続は `epoll_create1`（`events: 0`）＋ `AsyncFd` で `EPOLLHUP | EPOLLERR` のみを 0% CPU で監視し、クライアント切断時に実行中のビルド（`bwrap` 子プロセス含む）や取得処理を即座に中断します。

### 2. 評価・スケジューラ・Substituter 高速化
- **並列スケジューラと重複排除**: `BuildScheduler` は要求された出力のみを解決対象とし、`drv_cache`（上限 65,536 件）、`SingleFlight` による同一パス・同一導出の重複排除、`max-jobs` によるビルド並列化と入力の並列リアライズを行います。
- **並列 Substituter フェッチ**: `.narinfo` の探索は BFS ウェーブで最大 16 並列、正/負キャッシュ（最大 65,536 件）により重複 HTTP 問い合わせを抑制します。NAR 本体の取得は最大 8 並列で行い、複数の substituter を跨ぐクロージャもトポロジカル順・Ed25519 署名検証付きで取得します。
- **SQLite インデックス最適化**: `ValidPaths` のハッシュ部プレフィックス検索を範囲比較へ最適化し、一括存在確認（`query_valid_paths_set`）および出力・参照・`DerivationOutputs` の単一トランザクション登録を行います。
- **評価の省力化**: `builtins.path` / `filterSource` / `toFile` はディスクから直接ハッシュ計算し、dirty Git ツリーでも決定的な `lastModified` を算出します。また `flake` の `.drvPath` 評価結果をキャッシュ（`--no-eval-cache` / `--refresh` で無効化・再評価）します。

### 3. `nix flake check` 完全互換実装
- C++ Nix と同等の出力スキーマ検査（`checks`, `packages`, `devShells`, `apps`, `formatter`, `overlays`, `nixosModules`, `nixosConfigurations`, `templates`, `bundlers`, `hydraJobs` 等）および `--no-build` / `--keep-going` / `--all-systems` を実装しています。
- 大規模 Flake（`nixosConfigurations` を含む構成や重い項目が 9 件以上）では `__flake-check-worker` サブプロセスへ評価を分離し、既定 6 GiB のソフト RSS 上限（`RNIX_FLAKE_CHECK_RSS_LIMIT_MB` で調整可）に達した時点で次インデックスを引き継いでワーカーを自動リサイクルします。
- 空きメモリが十分にある環境（`MemAvailable >= 44 GiB` かつ `max-jobs > 1`）では `packages` 検査中に `checks` の評価を並列先行実行でき、`--no-build` 指定時は `checks` 以外の `.drv` 永続化をスキップします。評価結果は `rnix-flake-check-v1` キーでキャッシュされ、2 回目以降はサブ秒で応答します。

---

## C++ Nix ハッシュ完全互換設計

C++ Nix（`2.28.0` 仕様基準、実バイナリ `2.31.2` 対照）とストアパス・`.drvPath`・出力ハッシュを一致させるため、4 つの不変条件と 16 項目の互換修正を全面適用しています。

### 中核不変条件（4 点）
1. **参照集合の型レベルソート＆重複排除と `:self` 分離**: `build_text_path_from_content_digest_in` / `build_ca_path_in` で `BTreeSet<StorePathRef>` を強制してハッシュバケット順による非決定性を排除し、`verify_ca_path_in` で自己参照 `:self` を分離検証、`NixHash::Ord` を nixbase32 順（逆順バイト比較）へ統一しています。
2. **単一 `0o100` 実行ビット判定と統一 NAR 走査**: `S_IXUSR` (`0o100`) 判定と共通実装（`snix_store::nar::{write_fs_to_nar, compute_fs_hash, git_hash_path}`）へ一本化し、CLI・評価器・ローカルストア・`castore` 間の NAR 走査差異を解消しています。
3. **論理 `store_dir` の全面貫通**: 定数 `STORE_DIR = "/nix/store"` の直接埋め込みを廃止し、`normalize_store_dir` / `current_store_dir` / `set_global_store_dir` / `with_store_dir_guard` / `*_in` 系 API により、`NIX_STORE_DIR`・`store-dir`・`--store local?root=...&store=...` を全ストアパスフィンガープリント・ATerm・`builtins.storeDir` へ伝播させます。
4. **C++ Nix 実バイナリ対照の自動差分テスト**: `snix/cli/rnix/tests/rnix_cpp_hash_diff.rs` にて境界入力一式（下記主要項目）を実 C++ Nix バイナリと直接比較します。

### 主なハッシュ・プロトコル互換修正
- **評価器・組み込み (`snix/eval`, `snix/glue`)**: `toFile` 複数参照のソート、`builtins.path` / `filterSource` の単一実行可能ファイル `0o100` 記録・ルート symlink 解決（`canonicalize`）・`recursive`/`sha256` 強制評価、`appendContext` の未コンテキスト文字列対応・キー非引用展開、`hashString` のコンテキスト付き文字列許容、`convertHash` の `"base32"` エイリアス、大文字 hex（`HEXLOWER_PERMISSIVE`）、`--from` 指定時のインライン接頭辞拒否、`toJSON`（`NlohmannCompactFormatter`）と `toXML`（`%.6g`）の浮動小数点文字列表現整合。
- **Derivation・ATerm (`snix/nix-compat`, `snix/glue`)**: `DrvDeep` の `known_paths` / ストア `.drv` を辿る推移的クロージャ展開、`outputHash = ""`（`newHashAllowEmpty` 相当の all-zero FOD）・`__ignoreNulls`・複数出力 FOD の `||` チェック、Floating CA（`__contentAddressed`）・Impure（`__impure`）・Deferred・`text`・`git` 出力と `downstream_placeholder`、非 `__structuredAttrs` 時の文字列 `outputs` 分割、`__json` の `to_nix_json_string` 化、ATerm `write_system` 非エスケープ・`write_environment` キーエスケープ。
- **CLI・Fetcher・Daemon (`snix/build-glue`, `snix/nix-daemon`, `snix/cli/rnix`)**: `nix-hash` / `nix hash` の `0o100` 判定と `--truncate` の `compress_hash::<20>` 統一（`sri` 含む）、`nix-prefetch-url` / `nix store prefetch-file` の Flat ハッシュ既定（`--executable` / `--type` / `--unpack` 反映）、`nix derivation add` のトップレベル `"name"` 優先・`"structuredAttrs"` → `env.__json` 正規化、`add-file` 用 `DiskExtraHash::Flat` と FOD 用 `FlatFod` 分離、`fetchTree { type = "file"; narHash }` の `CAHash::Nar` 検証、dirty Git ツリーの `ls-files -z` 生バイト走査（submodules / `exportIgnore`）、`Fetch::Executable` の `nar_size` 修正、tar ハードリンク（`EntryType::Link`）と複数トップレベル／単一非ディレクトリ展開、`nix-daemon` の `parse_cam_str`・参照事前ソート・全アルゴリズム/`Text`/`Git`/`:self` 対応、ならびに chroot デーモン接続時にも機能する `DaemonClient::ingest_nar_from_path`（`Operation::NarFromPath` フォールバック）。

---

## 対応コマンド一覧

### ドロップイン・マルチコールアプレット（15 種）
`rnix` バイナリは実行名（`argv[0]`）または `rnix <applet> ...` で以下の 15 コマンドを自動振り分けします（サブコマンド単体を渡した場合は `nix <subcommand>` として実行）。また `rnix install-symlinks <bindir>` で 15 本のシンボリックリンクを一括配置できます。

| カテゴリ | コマンド |
| :--- | :--- |
| **モダン Nix CLI** | `nix` |
| **クラシック Nix CLI** | `nix-build`, `nix-instantiate`, `nix-store`, `nix-hash`, `nix-env`, `nix-shell`, `nix-prefetch-url`, `nix-copy-closure`, `nix-collect-garbage`, `nix-channel` |
| **デーモン** | `nix-daemon` |
| **NixOS ツール** | `nixos-rebuild`, `nixos-option`, `nixos-version` |

### `nix` サブコマンド
- `eval`, `build`, `derivation`（`show`, `add`）, `path-info`
- `hash`（`file`, `path`, `convert`, `to-sri`, `to-base32`, `to-base16`, `to-base64`）
- `key`（`generate-secret`, `convert-secret-to-public`）
- `store`（`ping`, `info`, `add-file`, `add-path`, `add`, `dump-path`, `cat`, `ls`, `gc`, `delete`, `optimise` / `optimize`, `verify`, `sign`, `prefetch-file`）
- `flake`（`metadata` / `info`, `show`, `lock`, `update`, `check`, `init`, `new`）
- `copy`, `develop`, `shell`, `run`
- `profile`（`list`, `install`, `remove`, `history`, `rollback`, `wipe-history`）
- `repl`, `daemon`, `config show` / `show-config`

### `nixos-rebuild`
- **アクション**: `switch`, `boot`, `test`, `build`, `dry-build`, `dry-activate`, `build-vm`, `build-vm-with-bootloader`, `build-image`, `edit`, `repl`, `list-generations`
- **主なフラグ**: `--flake`, `--no-flake`, `--store-path`, `-p` / `--profile-name`, `--rollback`, `-c` / `--specialisation`, `--install-bootloader`, `--target-host`, `--build-host`, `--use-remote-sudo` / `--sudo`, `--json`, `--no-link`, `-o` / `--out-link`, `--no-net`（`switch-to-configuration` の終了コードを忠実に伝播）

---

## ビルド・インストール方法

### 動作要件（Linux）
- **Rust ツールチェーン**: `rustc` / `cargo` >= 1.95.0（Edition 2024）
- **ビルド依存**: `protoc`（Protocol Buffers コンパイラ）、`pkg-config`、`cmake`、C コンパイラ（`aws-lc-sys` 用）、`libsqlite3-dev`（`sqlite`）、`zstd` / `xz` / `zlib` 開発ライブラリ
  - `rnix-cli` 単体のビルドには FUSE は不要です（ワークスペース全体の FUSE クレートや関連テストをビルド・実行する場合のみ `libfuse3-dev` が必要です）。
- **実行時依存**: `bubblewrap`（`bwrap` 0.9+）、`busybox`（または `/bin/sh`）、`git`、`coreutils`、CA 証明書（`ca-certificates`）
- **任意**: 高速リンク用 `mold`

### ビルド手順
リポジトリ直下の `snix/` ディレクトリ内でビルドすると、`PROTO_ROOT` は自動的に `../..` として解決されます。

```bash
cd snix
cargo build --release -p rnix-cli
```

> **補足**: `snix/` ディレクトリ単体をリポジトリ外へ取り出してビルドする場合は、直下に `snix/` を配置した親ディレクトリを環境変数 `PROTO_ROOT` に指定してください。

### ドロップイン・シンボリックリンクの一括配置
```bash
./snix/target/release/rnix install-symlinks /usr/local/bin
```

### NixOS での統合利用
- `nix.package` に `rnix` を指定すると、システムの `nix` / `nix-*` / `nixos-*` および `nix-daemon.service` / `nix-daemon.socket` がそのまま置き換わります。
- `nix-daemon` は `LISTEN_PID` / `LISTEN_FDS`（fd 3）による systemd ソケットアクティベーションに対応しており、`/nix/var/nix/daemon-socket/socket` を介して非特権ユーザーからの評価・ビルド・GC を受け付けます。

---

## 使用例

```bash
# Nix Flakes のロック・検査・チェック・評価・ビルド・実行
nix flake lock
nix flake metadata --json
nix flake show --json
nix flake check --no-build
nix flake check --keep-going --all-systems
nix eval .#greeting --raw
nix build .#default --print-out-paths --no-eval-cache
nix run .#default
nix develop .#default
nix shell .#hello -c hello

# クラシック Nix CLI ワークフロー
nix-instantiate default.nix
nix-build default.nix -A myPkg
nix-store -q --requisites ./result

# バイナリキャッシュ鍵生成・署名・コピー・ストア検証
nix-store --generate-binary-cache-key my-cache-1 cache.sec cache.pub
nix store sign -k cache.sec /nix/store/...
nix copy --to file:///tmp/my-cache /nix/store/...
nix store verify --all

# NixOS システム再構築・世代管理・ロールバック
nixos-rebuild build --flake /etc/nixos#my-host
nixos-rebuild dry-build --flake /etc/nixos#my-host
nixos-rebuild switch --flake /etc/nixos#my-host --install-bootloader
nixos-rebuild switch --store-path /nix/store/...-nixos-system-...
nixos-rebuild list-generations --json
nixos-rebuild switch --rollback

# Nix Daemon (プロトコル 1.37) 起動
nix-daemon --daemon
nix-daemon --listen /nix/var/nix/daemon-socket/socket
nix-daemon --stdio
```

---

## 環境変数・チューニング

| 環境変数 | 用途・既定値 |
| :--- | :--- |
| `SNIX_BUILD_SANDBOX_SHELL` | サンドボックスビルダーやテストで使用するシェルバイナリ（例: `busybox` や `/bin/sh`） |
| `NIX_REMOTE` | `daemon` 指定時に Unix ソケット経由で `nix-daemon` へ接続 |
| `NIX_CONFIG` | 追加の `nix.conf` 設定行をインライン指定 |
| `NIX_CONF_DIR` / `NIX_USER_CONF_FILES` | `nix.conf` 探索先の上書き |
| `NIX_STORE_DIR` / `NIX_STATE_DIR` / `NIX_LOG_DIR` | 論理 `storeDir` と実ストアパス（C++ Nix 同様に両方へ適用。`store-dir` 設定や `--store local?root=<R>&store=<S>` でも指定可）・DB/状態・ログディレクトリの上書き |
| `CPPNIX_BIN` | `rnix_cpp_hash_diff` 差分テストで対照とする C++ Nix バイナリのパス |
| `NIX_PATH` | `<nixpkgs>` 等の検索パス（`-I` と併用） |
| `RNIX_FLAKE_CHECK_RSS_LIMIT_MB` | `nix flake check` 分離ワーカーをリサイクルするソフト RSS 上限（MiB、既定 `6144`） |
| `RNIX_FLAKE_CHECK_FORCE_ISOLATED` | `1` を指定すると対象数にかかわらず `nix flake check` を常に分離ワーカーで実行 |
| `RNIX_FLAKE_CHECK_SEQUENTIAL` | `1` を指定すると高メモリ環境での `checks` 先行並列評価を抑止 |

---

## テストと検証状況

### ユニット・結合・E2E テストの実行
```bash
cd snix
cargo test -p snix-eval -p snix-glue -p snix-store -p snix-build -p snix-build-glue \
  -p rnix-local-store -p nix-daemon -p rnix-cli
cargo test -p nix-compat --features "daemon serde"
cargo check --workspace

# C++ Nix 実バイナリとのハッシュ差分テスト（14 項目）
CPPNIX_BIN=<path-to-cpp-nix> cargo test -p rnix-cli --test rnix_cpp_hash_diff
```

> **テスト時の注意**: テスト環境で `SNIX_BUILD_SANDBOX_SHELL` に `ash` 組み込みコマンドのみを持つ `busybox-sandbox-shell` を指定すると、`/bin/sh` 内で外部コマンド（`mkdir` / `cat` / `chmod` 等）を呼ぶ合成サンドボックステスト（`lowmem_local_store`, `rnix_step6_daemon`, `rnix_e2e_compat`）が失敗します。直接テストを実行する際は `CONFIG_FEATURE_SH_STANDALONE=y` でビルドされた静的 `busybox` を指定してください。

カバーしている主なテストスイート:
- **`snix-eval` / `snix-glue`**: RFC 148・`seq`/`deepSeq`/`trace` 評価順・`unsafeGetAttrPos` 属性位置保持・Flakes v7・直接ディスクハッシュ・`eval-okay-autoargs.nix`・`toJSON`/`toXML` 浮動小数点シリアライズ等の言語／評価互換テスト。
- **`snix-store` / `rnix-local-store` / `snix-build` / `snix-build-glue`**: ディスク直結 NAR ストリーミング・`0o100` 統一 NAR ハッシュ・symlink 保護付き削除・実 `bwrap` ビルド・`SingleFlight`・並列 `.narinfo` BFS / Substituter テスト。
- **`nix-daemon` / `nix-compat --features "daemon serde"`**: プロトコル 1.37 全主要操作往復・64 MiB 大規模 `AddToStore` / `AddTextToStore`・`Text`/`Git`/`:self` 検証テスト（`rnix_step6_daemon` + `lib` テスト）、Zero-RAM ローカルストア統合・FOD・`outputChecks`・`buildenv`・失敗出力伝播テスト（`lowmem_local_store`）、ATerm・Derivation 出力・`NixHash` 互換テスト（1,788 passed; 3 ignored）。
- **`rnix-cli`**: 15 コマンドシンボリックリンク実行・Flake ロック/ビルド/署名キャッシュ・推移的 Flake ロックとデーモン往復（`NarFromPath` フォールバック含む）・`nixos-rebuild --store-path` と終了コード伝播・`nix-build '{}'`・`nix flake check`（全スキーマ/`--keep-going`/cache/ワーカーリサイクル）E2E テスト（`rnix_e2e_compat` 8 件）、および C++ Nix 対照の **14 カテゴリ差分テスト**（`rnix_cpp_hash_diff`）。

### 実機 NixOS での検証実績
- 実運用 NixOS（`nixos-unstable` / Ringo OS）上で `nix-daemon.service` およびシステム標準の `nix` / `nixos-rebuild` として常駐稼働し、フル OS 構成のビルド・世代切替を継続運用中。
- C++ Nix `2.35.6+1` との比較において、`nixosConfigurations` を含む主要 Flake 出力の `.drvPath` 1:1 一致、および `nix flake check --no-build` の 65/65 `.drv` 完全一致・`eval-cache` ヒット時のサブ秒応答（約 0.27 秒）を確認済み。
- C++ Nix `2.31.2` との `rnix_cpp_hash_diff` 14 項目（`toFile` 複数参照、`path`/`filterSource` 実行ビット/symlink、`DrvDeep`、空 `outputHash`・複数出力 FOD、ATerm キーエスケープ、`appendContext`、`nix-hash --truncate`、`prefetch-file`/`nix-prefetch-url`、カスタム `storeDir`、`derivation add` 構造化属性、Fetcher `file`/`git`/`tarball`、Floating CA/Impure/Deferred/`text`/`git`/文字列 `outputs`、`hashString`/`convertHash`/`add-file`、`toJSON`/`toXML` 浮動小数点）で全件ハッシュ完全一致を確認済み。
- `MemoryMax=2G` / `MemorySwapMax=0` 制限下の検証において、システム `.drv` の `--dry-run` がピーク RSS 約 44.3 MiB で完了すること、およびデーモンが連続ビルド後も RSS 数十 MiB 台で安定し `kill -9` 切断後に `bwrap` 子プロセスを即座に終了することを確認済み。

---

## 既知の特性・制約

- **Linux 専用**: サンドボックス（`bubblewrap` + Linux 名前空間）、プライベートマウント名前空間再マウント、およびクライアント切断検知（`epoll`）に Linux 固有のカーネル機能を使用します。
- **評価フェーズのメモリ消費特性**: ビルド・デーモン・ストア参照・`--dry-run` は低メモリ設計である一方、Nix 評価器（`snix-eval`）は参照カウント（`Rc`）ベースのため、大規模 NixOS 構成のコールド評価では GC ベースの C++ Nix より評価ピーク RSS が大きくなります。`nix flake check` では分離ワーカー＋RSS リサイクル＋`eval-cache` によりメモリ上限内に収まるよう制御しています。
- **`builtins.nixVersion` の意図的差異**: RNIX 識別子として `builtins.nixVersion = "2.28.0-rnix"` を維持しているため、`builtins.nixVersion` 自体を出力や Derivation 入力へ直接埋め込む式は C++ Nix と異なる値になります。

---

## リポジトリ構成

```text
RNIX/
├── LICENSE          # GNU General Public License v3.0
├── PROVENANCE.md    # 上流 Snix からの派生情報・ライセンス注記
├── README.md        # 本ドキュメント
└── snix/            # Cargo ワークスペース（全 26 クレート）
    ├── Cargo.toml / Cargo.lock
    ├── cli/rnix/    #   マルチコールバイナリ rnix (rnix-cli)
    ├── eval/        #   Nix 言語評価器 & builtin-macros
    ├── glue/        #   Flakes v7・builtins・SnixStoreIO
    ├── build/       #   bubblewrap サンドボックス & ストリーミング実行
    ├── build-glue/  #   BuildScheduler・Fetcher・ビルダー・SingleFlight
    ├── local-store/ #   rnix-local-store (SQLite v10 / nix.conf / profiles / GC)
    ├── nix-compat/  #   DERIVATION / NAR / Nix Daemon 1.37 ワイヤープロトコル
    ├── nix-daemon/  #   SnixDaemon 実装
    ├── store/       #   PathInfoService・ディスク直結 NAR ヘルパー
    ├── castore/     #   コンテンツアドレス指定ストア抽象
    └── third_party/wu-manber/  # ベンダー済み依存クレート
```

---

## 出典・ライセンス

本プロジェクトは **Snix**（`https://git.snix.dev/snix/snix.git`, commit `995d39be5d902a49b74d8cf3cbac4354df4c516e`）をベースに構築されています。  
ライセンスは **GNU General Public License v3.0** です。詳細は [`LICENSE`](LICENSE) および [`PROVENANCE.md`](PROVENANCE.md) を参照してください。
