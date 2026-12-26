# GT500 Suzuka & Oval Wireframe Driving Simulator

ブラウザ上で動作する3Dワイヤーフレーム／シェーディング対応のGT500ドライビングシミュレーターです。バックエンドやビルド不要の単一HTML構成のため、GitHub Pagesへそのまま公開できます。

## 主な機能

- **コース**: Suzuka (5,807m) / Banked Oval / Test Circuit (2,087m)
- **走行AI & 学習機能**: セクター／区間別の自動学習、Top30ラップ記録、ゴースト再生、持ち帰り録画ログ（30Hz JSON）とGemini対策パッチ（`gt500_gemini_patch_v1`）の自動判別インポート
- **AI判定用4分割カメラ (`AI_QUAD`)**: 後方高俯瞰・真上俯瞰・前方ノーズ・後方低角の4視点同時表示＆録画焼き込み（`BIN#` / `dE` / スリップ角 / 操舵角）
- **USBハンコン対応**: Web Gamepad API による機種別プロファイル管理・自動キャリブレーション（Logicool GT Force Pro 等）
- **全データ完全バックアップ／復旧 (`gt500_full_backup_v1`)**: 学習データ・記録・ゴースト・制御チューニング・ハンコン設定・起動設定・直近録画ログを一括保存・復元

## GitHub Pages 公開手順

1. GitHub で新しいリポジトリを作成します。
2. このZIP内の全ファイル（`index.html`, `.nojekyll`, `.gitignore`, `README.md`）をリポジトリのルートへアップロード（または `git push`）します。
3. リポジトリの **Settings → Pages → Build and deployment** を開きます。
4. **Source** を `Deploy from a branch`、**Branch** を `main` / `/ (root)` に設定して **Save** を押します。
5. 数十秒〜数分後、`https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます。

## 基本操作

| キー | 操作 |
| --- | --- |
| `W` `A` `S` `D` / 矢印キー | アクセル・ブレーキ・ステアリング |
| `Space` | DEMO（AI自動走行） / PLAY（手動運転）切替 |
| `C` | カメラ視点切替（`AI_QUAD` 4分割含む） |
| `T` | コース切替 |
| `V` | 描画モード切替（WIRE / SHADED / HYBRID） |
| `Shift + R` | 走行シーン録画 & 持ち帰り学習ログ記録 |
| `M` | エンジン音 ON / OFF |

## セキュリティ上の注意

- Gemini APIキーはHTML内には保存されず、各利用者のブラウザ内 `localStorage` にのみ保存されます。
- 「Gemini APIキーを同梱する」を有効にして書き出した完全バックアップJSONは、公開リポジトリへコミットしないでください（`.gitignore` により除外設定済みです）。
