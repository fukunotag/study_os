# Study OS

ブラウザ上で動作する、iPad対応のデスクトップ型学習環境です。

## 現在の状態

初期基盤（Foundation）を実装しています。

- デスクトップ画面とスタートメニュー
- アプリウィンドウの起動・最小化・最大化・終了
- ウィンドウのドラッグ移動・リサイズ
- タスクバーの中央寄せ／左寄せ
- 日付表示と月移動できるカレンダー
- 設定アプリ（壁紙変更・表示方法）
- 設定と壁紙のブラウザ内保存

## 起動方法

GitHub Pages を有効にすると公開URLから起動できます。

1. Repository の Settings を開く
2. Pages を開く
3. Build and deployment の Source を「Deploy from a branch」にする
4. Branch を「main」、Folder を「/ (root)」にして Save

## 構成方針

- Frontend: GitHub Pages（HTML / CSS / JavaScript）
- Backend: Google Apps Script（今後接続予定）
- Data: Google Drive / Google Sheets（今後接続予定）

APIキーや個人情報などの秘密情報をフロントエンドに置かないこと。GAS側で認証・権限確認を行うこと。

## 注意

現在はUI基盤のみです。学習管理機能、Google連携、ユーザー認証はまだ実装していません。壁紙は現在のブラウザ内に保存されます。
