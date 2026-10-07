# 2026-10-07 Electronとビルド依存の更新
- Electronを43.2.0から43.7.8へ同じメジャー内で更新した。
- npm audit fix --ignore-scriptsで互換範囲の依存を更新し、lockfileへ固定した。強制的な旧electron-builderへの変更は行わない。
- npm run check、npm run smoke、npm run dist、git diff --check成功。
- dist/提出物連続確認ツール Setup 1.6.1.exeに更新版インストーラーを生成した。既存アプリへのインストールはしていない。既存の評価・設定・キャッシュに触れていない。
- npm auditの最終結果: high/critical=0、moderate=8。残るsprintf-js経由の警告は修正版がなく、npmの提案は破壊的な旧ビルドツールへの切り替えである。
- インストーラーは従来どおり署名証明書なし。実Office提出物と通常ユーザーの既存評価データでの確認は今回行っていない。
