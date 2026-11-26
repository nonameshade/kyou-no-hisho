# CLAUDE.md — 「今日の秘書」開発ルール

**作業前に必ず `HANDOFF.md` を全部読むこと。** プロダクトの全体像・データモデル・処理の地図・これまでの経緯が書いてある。

## 絶対ルール
- **ビルドなし・フレームワークなしの vanilla JS** を維持する。npm依存・トランスパイル・モジュール分割はしない（GitHub Pagesで無ビルド公開のため）。
- ロジックは `app.js`、スタイルは `styles.css`、DOMは `index.html` に集約。ファイルを増やさない。
- コード変更後は必ず `node --check app.js` で構文チェックする。
- **コードを変更したら `sw.js` の `const CACHE = "hisho-vN"` の N を必ず +1 する。** 忘れると利用者に更新が届かない。あわせて `app.js` の `const APP_VERSION` も同じ番号に揃える（設定画面に表示される）。
- `state` の構造を変えるときは `migrate()` に新バージョンの移行処理を追加し、既存データ（localStorage/スプレッドシート）を壊さない。
- `Code.gs`（Apps Script）を変更したら、手順書に「デプロイを管理→新バージョン」で更新するよう明記する（「新しいデプロイ」はURLが変わるので禁止）。
- **挙動（仕様）を変更・追加したら `SPEC.md` の該当箇所も必ず更新する。** SPEC.mdは動作仕様の正となるドキュメント。コード修正とセットで直すこと。

## テスト環境と本番反映のフロー
利用者はUIをPCのブラウザで確認する。変更はいきなり本番(GitHub Pages)に出さず、次の流れにする:
1. 変更はローカルで行い、コミット/pushせずに置いておく(作業ツリー＝テスト環境の中身)。
2. テスト用サーバーを起動し、利用者に `http://localhost:8000/` で確認してもらう(起動済みなら再読み込みだけでよい)。キャッシュを無効にするため、素の `python -m http.server` ではなく次を使う(PowerShell、作業ディレクトリ不問):
   ```
   python -c "import http.server as s,functools as f;exec('class H(s.SimpleHTTPRequestHandler):\n def end_headers(self):\n  self.send_header(\'Cache-Control\',\'no-store\');super().end_headers()');s.ThreadingHTTPServer(('127.0.0.1',8000),f.partial(H,directory=r'c:\workspace\kyou-no-hisho')).serve_forever()"
   ```
   iPhone SE3向けの見た目は、ChromeのDevTools(F12)のデバイスモードで「iPhone SE」を選んで確認してもらう。
3. 利用者が「採用」と言ったものだけコミットして `main` にpushする(このとき `sw.js` のCACHE版数と `APP_VERSION` を上げる)。不採用のものは元に戻す。
- `localhost`/`127.0.0.1` で開くと自動的にテストモードになる(`IS_TEST`、SPEC.md 4.5)。スプレッドシートへは一切書き込まず、設定の「本番データをコピー」で本番データを読み取って丸ごと置き換えられる。

## 作業の締め方
変更が終わったら、利用者（非エンジニア）向けに次を日本語で簡潔に伝える:
1. GitHubに上書きアップロードするファイル名
2. Apps Scriptの更新要否（Code.gsを触ったときのみ）
3. 変更点の要約

## スタイル/UIの慣習
- カラーは `styles.css` の `:root` のCSS変数を使う。アクセント色 `--accent: #0E7C66`。
- ボタン配置は「キャンセル左下・保存右下」で統一。
- 4つのpointerイベント系統（並べ替え/スワイプ/マーク移動/今日タブのカード長押しドラッグ）が併存するので、新しいドラッグ系を足すときは既存と競合しないか確認する。
- 日本語UI。「今日」表記（「きょう」ではなく）。
