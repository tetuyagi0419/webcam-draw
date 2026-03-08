# WebCam Draw — Docker版

## ファイル構成

```
webcam-draw/
├── .vscode/
│   ├── tasks.json        ← VSCode タスク定義
│   └── extensions.json   ← 推奨拡張機能
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
└── webcam-draw.html
```

---

## VSCode から起動する（推奨）

### 方法1: タスクメニューから（一番楽）

1. VSCode でこのフォルダを開く
2. `Ctrl+Shift+P`（Mac: `Cmd+Shift+P`）→ `Tasks: Run Task` を選択
3. 以下のタスクが表示されるので選ぶ：

| タスク名 | 内容 |
|----------|------|
| 🚀 起動 (docker compose up) | コンテナをビルド＆起動 |
| ⏹ 停止 (docker compose down) | コンテナを停止 |
| 🔄 再ビルド＆起動 | HTMLを変更したあとに使う |
| 🌐 ブラウザで開く | localhost:8080 を開く |

> **ショートカット**: `Ctrl+Shift+B`（Mac: `Cmd+Shift+B`）で「🚀 起動」を直接実行できます

### 方法2: Docker 拡張機能のサイドバーから

1. 左サイドバーの 🐳 Docker アイコンをクリック
2. **Containers** に `webcam-draw` が表示される
3. 右クリック → `Start` / `Stop` で操作

---

## コマンドラインから起動する場合

```bash
docker compose up -d
open http://localhost:8080
```

## 注意事項

- `localhost` でアクセスする限り、HTTP でもカメラが使えます
- 別のPCからアクセスする場合は HTTPS が必要です（Let's Encrypt などで対応）
