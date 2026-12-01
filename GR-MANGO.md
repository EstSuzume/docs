# NetBSD/evbarm for GR-MANGO（非公式）

NetBSD/evbarmをGR-MANGOに移植したものです。

だいたい[GR-PEACH](GR-PEACH.md)と同じです。

| | GR-PEACH | GR-MANGO |
| ---- | ---- | ---- |
| フラッシュメモリ | 8MB | 10MB |
| DAPLink ディレクトリ | `lpc11u35_gr_peach_if` | `lpc11u35_gr_mango_if` |
| DAPLink バイナリ | `lpc11u35_gr_peach_if_crc.bin` | `lpc11u35_gr_mango_if_crc.bin` |
| u-boot config | `grpeach_netbsd_defconfig` | `grmango_netbsd_defconfig` |
| NetBSD kernel conf | `GR_PEACH` | `GR_MANGO` |
| `KERNEL_PA` | `0x20100040` | `0x60000040` （OctaRAM の先頭 + 64） |
| DTB | `r7s72100-gr-peach-netbsd.dtb` | `r7s9210-gr-mango-netbsd.dtb` |

その他、細々とした箇所の peach / PEACH は mango / MANGO に置き換えて読んでください。

どちらもCPUはCortex-A9シングルなのでuserland（SDカード）は共通に使えますが、メモリマップや周辺デバイスなど内部の仕様はかなり異なります。
