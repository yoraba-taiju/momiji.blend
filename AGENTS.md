# AGENTS.md

Blender のモデル（`body.blend`）を置くリポジトリ。エージェントが Blender を操作するための MCP サーバーを、このリポジトリに設定してある。

## Blender MCP

公式の Blender Lab MCP サーバー（[lab/blender_mcp](https://projects.blender.org/lab/blender_mcp)）の v1.0.3 を使う。
[.mcp.json](.mcp.json) に `blender` という名前で登録してあり、Claude Code ではツールが `mcp__blender__*` として見える。

```
MCP クライアント  ⇐ stdio ⇒  blender-mcp  ⇐ TCP localhost:9876 ⇒  Blender のアドオン
```

- **サーバー**（`blender-mcp`）: `.venv-blender-mcp/` の venv に入れる。venv は Git 管理外。
- **アドオン**: Blender に入れる拡張機能「MCP」（`bl_ext.user_default.mcp`）。Blender 5.1 以上が要る。
- サーバーとアドオンは同じバージョンにそろえる。

### 使うとき

1. Blender で対象の `.blend` を開いておく。アドオンは Blender の起動時に `localhost:9876` で待ち受けを始める。
2. `get_blendfile_summary_path_info` で、開いているファイルが自分のチェックアウトのものかを確かめる。
   接続先は `localhost:9876` で待ち受けている Blender で、どのチェックアウトから呼んだかとは関係しない。
3. `get_objects_summary` などでシーンを調べてから操作する。
4. 変更は開いている Blender の中に入る。ファイルには、保存するまで残らない。

ツールが Blender に届かないときは、Blender が起動しているかと、9876 番が待ち受けているかを確かめる。

```powershell
Get-NetTCPConnection -LocalPort 9876 -State Listen
```

### セットアップ

**サーバー**は、チェックアウトごと（clone や worktree を作るたび）に入れる。Python 3.10 以上が要る。

```powershell
python -m venv .venv-blender-mcp
```

```powershell
.\.venv-blender-mcp\Scripts\python.exe -m pip install "git+https://projects.blender.org/lab/blender_mcp.git@v1.0.3#subdirectory=mcp"
```

`.mcp.json` は、この venv の `Scripts/blender-mcp.exe`（Windows での配置）を相対パスで指している。
Claude Code は、`.mcp.json` のサーバーを初めて使うときに承認を求める。

**アドオン**は、マシンと Blender のバージョンごとに 1 回入れる。サーバーと同じタグのソースからビルドして入れる。
`<src>` はソースを置く場所、`<out>` は zip の出力先（既にあるディレクトリ）、`<blender>` は `blender.exe` のパス。

```powershell
git clone --depth 1 --branch v1.0.3 https://projects.blender.org/lab/blender_mcp.git <src>
```

```powershell
& <blender> --command extension build --source-dir <src>\addon\blender_mcp_addon --output-dir <out>
```

```powershell
& <blender> --command extension install-file -r user_default --enable <out>\mcp-1.0.3.zip
```

入れたあと、Blender の Preferences → System → Network で **Allow Online Access** を有効にして、Blender を起動し直す。
アドオンが待ち受けを始めるかどうかは Blender の起動時に決まり、無効のまま起動した Blender は、あとから有効にしても待ち受けを始めない。
起動し直さないときは、Preferences → Add-ons の「MCP」の設定にある **Start MCP Bridge Server** を押す。

### 確かめ方

Claude Code では、登録とサーバーの起動を次のコマンドで確かめる。

```powershell
claude mcp get blender
```

結果の `Status` は、次のように読む。

- `Pending approval`: まだ承認していない。このフォルダで `claude` を起動して、求められた承認をする。
- `Connected`: サーバーを起動できた。Blender まで届いているかは、`get_objects_summary` を呼んで確かめる。
