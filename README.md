# AirShare (`lan-p2p-share`)

Windows と iPhone（Safari）などの間で、5桁のコードや QR コードを使ってファイルを送受信するための単一ページ Web アプリです。
自分の端末間で手軽にファイルを受け渡したくて作りました。WebRTC DataChannel や Web Crypto、ブラウザ上での並列転送の実装例として参考になれば幸いです。

## 公開 URL

https://ushioda-riku.github.io/lan-p2p-share/

## コンセプト

- **ステートレス・単一ファイル構成**: Cookie や Web Storage（`localStorage` / `sessionStorage` / `IndexedDB`）を使わず、`index.html` 単体・オンメモリのみでセッション管理
- **エンドツーエンド暗号化**: Web Crypto API による ECDH (P-256) 鍵交換 + AES-256-GCM 暗号化と SAS 確認表示
- **WebRTC P2P 転送 + MQTT リレーフォールバック**:
  - シグナリングとフォールバックに MQTT over WebSocket を使用し、接続確立後は 3 並列の WebRTC DataChannel（`ordered: false`、64 KB チャンク）へ昇格
  - リレー時は BBRv3 風の輻輳制御、バイナリ SACK、適応型 XOR パリティ FEC を適用
  - 送受信の暗号化・圧縮（`CompressionStream("deflate")` / LZ4 フォールバック等）を Web Worker プールへオフロード
- **iOS Safari 向け対策**: 大容量受信時は OPFS（Origin Private File System）へ逐次書き出し、バックグラウンド遷移時のタイムアウト切断を緩和

## 実測の目安

- 同一 LAN での WebRTC P2P 直結時: 160〜300 Mbps 程度（環境依存）
- 1 MB 以下の複数ファイルバッチ送信時: 最大 3 ファイル並列ストリーム送信

## 注意事項

- デフォルトのシグナリング／リレー先には公開テスト用 MQTT ブローカー（EMQX / HiveMQ / Mosquitto）を指定しています。検証・個人利用を前提としており、継続的な大容量転送や本番用途では自前ブローカーへの差し替えを推奨します。
- 個人制作の実験ツールであり、動作やセキュリティの保証は行いません。自己責任でご利用ください。