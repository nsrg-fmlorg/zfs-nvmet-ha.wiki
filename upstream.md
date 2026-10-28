# upstream

この構成に固有のものは ZFS の外に置き、upstream には汎用の部品として出す。

## ClusterLabs/resource-agents: nvmet の ANA と cntlid (未送信)

nvmet の agent 3 本に、ANA と controller ID の範囲を足す。ANA を扱う PR や issue は先行例が無かった (2026-10-28 に検索)。

| agent | 足すパラメータ | 範囲の根拠 |
|---|---|---|
| nvmet-subsystem | `cntlid_min`、`cntlid_max` | 1〜65519 (`NVME_CNTLID_MAX`、`include/linux/nvme.h`)。新しい subsystem は min〜max で作られる (`drivers/nvme/target/core.c`) |
| nvmet-namespace | `ana_grpid` | 1〜128 (`NVMET_MAX_ANAGRPS`、`drivers/nvme/target/nvmet.h`) |
| nvmet-port | `ana_grpid`、`ana_state` | 状態は optimized / non-optimized / inaccessible / persistent-loss / change (`drivers/nvme/target/configfs.c`) |

nvmet-port は reload でも状態を書き直すので、ポートを止めずに経路を切り替えられる。グループ 1 以外は start で作り、stop で消す。

確かめたこと (`lab/agents.sh`、upstream 81e937fd に当てて、[run 40692344456](https://github.com/nsrg-fmlorg/zfs-nvmet-ha/actions/runs/40692344456)):

- meta-data が `ra-api-1.dtd` に合う
- configfs に書かれる値、範囲外の値を validate で拒否する
- stop でポートが ANA グループごと消える
- host から ANA ログを読むと、グループ 2 が start の後に inaccessible、reload の後に optimized
- `ci/build.sh` と同じフラグの shellcheck で、新しい指摘は無い (SC2223 は全 agent の既定値の書き方なので除く)

確かめていないこと: RDMA と FC の transport、Ubuntu 以外、Pacemaker の上での切り替え。

別件: nvmet-subsystem の `serial` の shortdesc が、`allowed_initiators` の文の貼り間違い。小さな別の PR にする。

## OpenZFS: 引き継ぎの時間

[検証結果](検証結果) の通り、時間の大半は MMP の待ち。安全を損なわずに縮められるかが第一の候補。測ってから issue で相談する。

先行例: [openzfs/zfs#12731](https://github.com/openzfs/zfs/pull/12731) (ZIL-PMEM、+21006/-4565)。2025-01-09 に stale として閉じられた。理由は DCPMM の終了、Linux の DAX の API が GPL 専用だったこと、ZIL のロックの変更による衝突。メンテナは「ZIL Kinds」の形には関心があると書いている。

ここから引く教訓:

- 大きな塊で出さない。小さく分けて出す。
- 特定のハードウェアに賭けない。
- CDDL から GPL 専用の symbol は呼べない。NTB を使うなら ZFS の外のドライバで。
