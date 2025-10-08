# Angular 13 Fundamentals Workshop — チュートリアル

まずは開発環境を素早く立ち上げるための最小限の手順を示します。詳細な背景や設計方針、運用上の注意点は `CLAUDE.md`（ナレッジベース）を参照してください。

[CLAUDE.md へ移動](./CLAUDE.md)

## 前提条件

- Git
- Node.js と npm（推奨: nvm / nvm-windows でバージョン管理）
- Angular CLI（グローバルにインストールする場合: `npm i -g @angular/cli`）

## 開発サーバー（素早く開始）

```powershell
git clone https://github.com/onehungrymind/angular13-fundamentals-workshop
cd angular13-fundamentals-workshop
npm install
npm start
```

`npm start` は `serve:all` を呼び出し、API（json-server）と Web を同時に起動します。Windows 環境で問題がある場合は、別々のターミナルで以下を実行してください:

```powershell
npm run serve:api
npm run serve:web
```

Web アプリはブラウザで http://localhost:4300 （または設定されたポート）で開きます。API は http://localhost:3000/ で確認できます。

## よく使うコマンド

- 単体テスト: `ng test`
- ビルド（本番）: `ng build --configuration production`
- コンポーネント生成: `ng g c <name>`
- サービス生成: `ng g s shared/services/<name>`

## トラブルシュート（簡易）

- ポート衝突: `ng serve --port <port>` を使ってポートを変更
- 依存関係の問題: `npm ci` を試す

---

詳細な手順集（ハウツー）や設計上の説明は `./.claude/` 配下のファイルを参照してください。
