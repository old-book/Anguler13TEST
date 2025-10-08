## ハウツーガイド（Cookbook）

この文書は、一般的なタスクを短時間で達成するための手順集です。具体的なコマンドや修正手順を示します。

1. 開発サーバーを起動する（Web と API 両方）

```bash
# 依存関係をインストール
npm install

# Web と API を同時に起動（package.json の start が serve:all を呼び出します）
npm start

# 個別に起動する場合
npm run serve:web   # Angular アプリを起動（デフォルト: ポート 4300）
npm run serve:api   # json-server を起動（デフォルト: ポート 3000）
```

2. 単体テストを実行する

```bash
ng test
```

3. ビルドする（本番用）

```bash
ng build --configuration production
```

4. 新しいコンポーネント / サービス を生成する（Angular CLI）

```bash
ng generate component <component-name>
ng generate service shared/services/<service-name>
```

5. API のモックを更新する

`server/db.json` を編集し、`npm run serve:api` を再起動します。

6. 既知のトラブルシュート

- ポート衝突: 既に 4200/4300/3000 が使われている場合、`ng serve --port <port>` や json-server のオプションでポートを変更します。
- Windows 環境での同時起動: `concurrently` の振る舞いに差が生じる場合、別々のターミナルで `serve:api` と `serve:web` を起動してください。

---

小さな手順やコマンド集はここに追記してください。頻出の操作は本ファイルにまとめ、詳細は `CLAUDE.md` の該当セクションへリンクしてください。
