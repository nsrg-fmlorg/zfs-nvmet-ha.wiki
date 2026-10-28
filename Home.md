# zfs-nvmet-ha wiki

汎用の 2 コントローラ機と ZFS + nvmet (NVMe-oF) で、デュアルコントローラのブロックストレージを作るための調べものと検証の記録。

| ページ | 中身 |
|---|---|
| [[構成]] | ZFS zvol + nvmet + ANA + Pacemaker の形、active-active の考え方 |
| [[ハードウェア候補]] | dual-port NVMe の 2 ノード機の一覧、NTB とバッテリの確認状況 |
| [[検証結果]] | lab での電源断からの引き継ぎ、MMP の設定と時間 |
| [[upstream]] | resource-agents への改修、OpenZFS への候補、先行例 |

検証の仕掛けは repo の `lab/` にあり、GitHub Actions の上で VM 3 台を起こして走る。
