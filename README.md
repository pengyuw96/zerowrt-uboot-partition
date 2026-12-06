# zerowrt-uboot-partition

这是 [zero-dream/zerowrt-firmware](https://github.com/zero-dream/zerowrt-firmware) 里 `storage/uboot-partition/` 的备份，只包含京东云等机型的 U-Boot 和 GPT 分区表，便于上游失效时仍能先刷 12M HLOS 分区，再刷固件。

本仓库不包含 ZeroWrt 的固件编译脚本或闭源算法。

快照来源提交：[`d6e097b`](https://github.com/zero-dream/zerowrt-firmware/tree/d6e097b54265803a6ae0a184a736d3a93ca22865)（2026-10-27，台北时间）

## 设备

这些机型都需要先刷对应的 U-Boot 和 GPT，再刷固件。当前 U-Boot 为 `chenxin527-260816_142236_3011049`，`history-version/` 里保留了上一份 `260102153309`。

| 设备 | HLOS | 分区表 | 目录 |
| --- | --- | --- | --- |
| jdcloud-re-cs-07 | 12M | rootfs 512M / 1024M / 2048M / 7168M | [uboot-partition/jdcloud-re-cs-07](uboot-partition/jdcloud-re-cs-07) |
| jdcloud-re-cs-02 | 12M | 双系统 rootfs 512M / 1024M / 2048M | [uboot-partition/jdcloud-re-cs-02](uboot-partition/jdcloud-re-cs-02) |
| jdcloud-re-ss-01 | 12M | 双系统 rootfs 512M / 1024M / 2048M | [uboot-partition/jdcloud-re-ss-01](uboot-partition/jdcloud-re-ss-01) |
| redmi-ax5-jdcloud | 12M | rootfs 1024M | [uboot-partition/redmi-ax5-jdcloud](uboot-partition/redmi-ax5-jdcloud) |

## 来源与许可

- 文件复制自 [zero-dream/zerowrt-firmware](https://github.com/zero-dream/zerowrt-firmware)，许可为 MIT，完整文本见 [LICENSE](LICENSE)。版权声明属于 ZeroDream（修改项目）和 VIKINGYFY（原项目）。
- 这些 U-Boot 镜像文件名标注为 chenxin527 构建，对应项目：[chenxin527/uboot-qsdk12.5-build](https://github.com/chenxin527/uboot-qsdk12.5-build)。
