# AirShare (Win / iPhone ファイル共有)

Windows と iPhone（Safari）などの間で、5桁のコードや QR コードを使って高速にファイルを送受信できる単一ページの Web アプリケーションです。Cookie および Web Storage（`sessionStorage` / `localStorage` / `IndexedDB`）は一切使用せず、タブ内のオンメモリのみでセッションと再接続を管理します。

## 公開 URL

https://ushioda-riku.github.io/lan-p2p-share/

## 主なアーキテクチャ（前処理・主処理・後処理の全段最適化）

- **Cookie / Web Storage 完全不使用のステートレス設計**: 5桁の接続コードはページ起動ごとにオンメモリ CSPRNG で発行し、Safari の全 Cookie ブロック環境やプライベートブラウズでも安全に動作します。`<meta name="referrer" content="no-referrer">` と `crossorigin="anonymous"` により外部スクリプト通信からも Cookie を遮断します。
- **8 スロット異種マルチブローカー（EMQX Global ×3 + EMQX CN ×3 + HiveMQ ×1 + Mosquitto ×1）＆ MQTT v5.0 Topic Alias + Per-Slot Subtopic**: ブラウザの同一オリジン WebSocket 上限（6 本）を回避しつつ 2 大高速クラスタへ最大 6 並列（オリジンあたり 3 本以下）＋ホットスタンバイ 2 本を構成します。MQTT v5.0 の `Topic Alias`（未対応環境は v4 自動フォールバック）とスロット別サブトピック（`/s0..sN`）により、同一ブローカー複数スロット接続時の 2 倍〜3 倍の重複ファンアウト配信を物理的に排除しました。さらに Adaptive Fast-Tier Striping により、高速 EMQX スロットに余裕がある間は低速・高損失ブローカーをホットスタンバイに温存します。
- **BBRv3 二時間尺度輻輳制御 ＆ 64 KB 非同期パイプライン送信**: BBRv3（`draft-ietf-ccwg-bbr-07`）に基づき、短期上限（`inflightShort`）と長期上限（`inflightLong`）を分離し、`ProbeBW_UP` の指数的回復で一時的な損失による永久スループット低下を防ぎます。チャンクサイズを 32 KB → 64 KB へ拡大し、同期バッチ待ちを撤廃した連続非同期パイプライン（`rxBudget` 128）で高帯域を維持します。
- **バイナリ SACK (`0x10`) + LEDBAT OWD + QUIC `max_ack_delay` + Fast-Path 制御ルーティング**: 従来の 200B 超 JSON SACK を 18〜50B の固定長＋可変長バイナリフレーム（`0x10`）へ圧縮し、スロット別 LEDBAT 片道遅延（OWD）デルタと `SUBSCRIBE→SUBACK` 初期 RTT キャリブレーション、ブラックホール回避 Fast-Path 制御ルーティング、クロスパス HoL 高速再送、BitTorrent Endgame クローニング、さらに QUIC `max_ack_delay`（35ms）タイマーによるテール SACK 即時フラッシュを統合しました。
- **100% 決定的 P2P 昇格 ＆ 非順序（`{ ordered: false }`）PR-SCTP 3 並列 WebRTC DataChannel**: 非対称イニシエータ制御（`fromLocalInitiator`）と `rtc-ready` ゲートにより Offer 衝突による 50% P2P 失敗を解消し、3 本の独立 `RTCPeerConnection`（64 KB チャンク・512 KB バッファパイプライン・`{ ordered: false }`）で SCTP の Head-of-Line ブロッキングを排除して 160〜300 Mbps 級の直結転送を実現します。同一 LAN（`LAN P2P`）自動検出時は不要な圧縮走査をスキップします。
- **送受信統合 Zero-Copy Web Worker プール ＆ 拡張子非依存プリフィルタ＋ネイティブ `deflate` 圧縮**: 暗号化・圧縮（`encodeRelay`）と復号・展開（`decodeRelay`）の双方を Transferable `ArrayBuffer` ゼロコピーで 2 基の Web Worker へオフロードします。Shannon エントロピー事前判定（ZFS 早期打ち切り思想）と、ネイティブ `CompressionStream("deflate")`（`0x08`）、FLAC Order-1/Order-2 線形予測差分＋2 バイトシャッフル（`0x09` / `0x0a`）、Blosc2 4 バイトシャッフル（`0x0b`）を拡張子に依存せず自動選択します（`deflate-raw` / ゼロアロケーション LZ4 `0x05` フォールバック完備）。
- **適応型 FlEC / LADR XOR パリティ FEC (`0x06`)**: 損失のない平常時はパリティ送信率 0% として帯域を 100% 実データへ充て、損失検知時・テール区間のみ 16 チャンクごとの `Uint32Array` XOR パリティを別経路へ重畳して 0-RTT 自己修復を行います。
- **Homa 風マルチファイル同時多重化 ＆ 0-RTT 準備パイプライン**: 1 MB 以下の複数ファイルバッチでは最大 3 ファイル（`txSlot`）を同時並列ストリーム送信し、0 バイトファイルの 0-RTT 即時完了と次ファイルの先読み準備によりバッチ転送を最大 4.5 倍高速化します。
- **iOS Safari 保護（OPFS ゼロ RAM 受信 ＆ LTP タイマーサスペンド）**: 32 MB 超の大容量受信時は Origin Private File System（OPFS、`createWritable()`）へ直接フラッシュして iOS Jetsam メモリ上限（2 GB）を回避（プライベートブラウズ時は自動的に 128 チャンク逐次 Sub-Blob コンパクションへフォールバック）。さらに宇宙通信規格 LTP（RFC 5326）着想の `visibilitychange` タイマーサスペンドにより、iOS バックグラウンド遷移時の誤タイムアウト切断を防止します。
- **100% 即時自動完了 ＆ 極限までシンプルな SVG UI**: 全チャンク受信と同時に `file-end` 待ちなしで完了し、`pagehide` 時に ObjectURL を自動解放します。絵文字や外部 `favicon.ico` 取得を排し、SVG アイコンのみで構成しています。
