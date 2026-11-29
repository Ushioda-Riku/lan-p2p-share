# AirShare (Win / iPhone ファイル共有)

Windows と iPhone（Safari）などの間で、5桁のコードや QR コードを使って高速にファイルを送受信できる単一ページの Web アプリケーションです。Cookie および Web Storage（`sessionStorage` / `localStorage` / `IndexedDB`）は一切使用せず、タブ内のオンメモリのみでセッションと再接続を管理します。

## 公開 URL

https://ushioda-riku.github.io/lan-p2p-share/

## 主なアーキテクチャ（送信・受信・後処理の全段最適化）

- **Cookie / Web Storage 完全不使用のステートレス設計**: 5桁の接続コードはページ起動ごとにオンメモリ CSPRNG で発行し、Safari の全 Cookie ブロック環境やプライベートブラウズでも安全に動作します。`<meta name="referrer" content="no-referrer">` と `crossorigin="anonymous"` により外部スクリプト通信からも Cookie を遮断します。
- **3 独立 `RTCPeerConnection` 並列 P2P ＆ 同一 LAN (`LAN P2P`) 自動検出ターボ**: `0.peerjs.com` が失敗しても E2EE AES-256-GCM チャネル上で `rtc-ready` 同期・双方向ホールパンチング試行（`rtc-reverse-req`）・3.0〜10.5 秒 ICE チェック耐性・QoS 1 `rtc-ice-batch` 交換により 3 本の独立した WebRTC ピア接続（各 `160 KB` 送信上限 ＝ 計 `480 KB` 同時パイプライン、16 KB `{ ordered: true }` チャンク）を確立します。`srflx` 公開 IP SHA-256 一致プローブ（`lan-probe`）および `getStats()` で同一 Wi-Fi / LAN 直結（`LAN P2P`）を検知すると不要な LZ4 走査を省略し、直結が Windows「パブリック ネットワーク」の mDNS 遮断等で阻まれている場合は案内を表示します。
- **iOS `Files.app` 音声ファイル保護 ＆ 直列リトライ読み込み**: ボイスメモ（`.m4a`）や `.wav` 選択時の `Files.app` サンドボックス失効・`NotReadableError` 対策として、ネットワーク再接続待機前に最大 96 MB までを直列 2 MB スライス（エクスポネンシャルバックオフ＋`FileReader` フォールバック）でメモリ上 `Blob` へ即時退避し、拡張子別 MIME 正規化（`audio/x-m4a` -> `audio/mp4` 等）と Screen Wake Lock、`file-abort` クリーンアップを行います。
- **MPNS（Per-Path Packet Numbers）+ OTIAS / BLEST + Homa 256-bit SACK ＆ 劣化ブローカー自動切替**: `draft-ietf-quic-multipath` に基づく経路別パケット番号、256-bit 拡張 `sackWords` ＋ Homa（`draft-ousterhout-tsvwg-homa`）の受信側 `SACK+GRANT` ホライゾン制御（先頭ブロック優先の輻輳ウィンドウバイパス再送）、さらに連続 RTO 損失検知によるサイレントブラックホール MQTT ブローカーの自動ローテーションを備え、双方向同時リレー送信でも途中停止しません。
- **Pre-AEAD O(1) 重複除外 + TLS 1.3 ドメイン分離 XOR-Nonce AEAD**: 16 バイトワード境界平文ヘッダ上の `seq` を復号・展開前に受信済みビットマップと照合し、重複パケットの暗号復号コストをゼロ化します。
- **ゼロアロケーション TypedArray LZ4 (`0x05`) & オフメインスレッド Worker プール**: 1 MB 先読みスラブと Shannon エントロピー事前判定（P2P 時 $H < 6.40$ / リレー時 $H < 7.30$）を組み合わせ、Browser Stream 初期化コストを排した同期 LZ4 ブロック圧縮（`0x05`）および `CryptoKey` 構造化クローンを用いた 2-Worker 復号プール（`ready`/`keyAck` 同期＋1s 安全タイムアウト付き）で受信側メインスレッドを解放します（`0x03` / `0x04` 互換、UI 長時間タスクは 50ms 境界で `scheduler.yield()` 分割）。
- **FlEC / Tetrys 系統的 16 チャンク XOR パリティ FEC (`0x06`)**: QoS 0 リレー上で 16 チャンクごとの `Uint32Array` XOR パリティを並列経路へ重畳し、単一パケット損失やテール損失を再送 RTT 待ちなしの 0 RTT で受信側が自己修復します。
- **100% 即時自動完了＆逐次 Sub-Blob コンパクション**: 受信側が全チャンク揃った瞬間に `file-end` 待ちなしで即座に `Blob` 完了（128 チャンクごとの逐次コンパクション、`completedTransfers` 応答、`navigator.canShare` 事前 1 バイトプローブ、`decoding="async"`、`contain: layout style paint`、`pagehide` 時 ObjectURL 解放）を行い、送信後 100% での停止を防ぎます。
- **インライン SVG ファビコン ＆ 極限までシンプルな SVG UI**: 絵文字や外部 `favicon.ico` 取得による 404 を排し、自端末・相手端末の 5 桁コード明示と SVG アイコンのみで構成しています。
