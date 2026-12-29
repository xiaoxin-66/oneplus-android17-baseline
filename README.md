# OnePlus Android 17 原厂基线库（33 机型）

从用户提供的 19 个 Android 17 系统分区包（`boot.img` / `init_boot.img` / `dtbo.img`，33 个仓库机型）
做深度分析得到的全机型基线数据。配套构建仓库：[xiaoxin-66/oneplus-kernel-ci](https://github.com/xiaoxin-66/oneplus-kernel-ci)。

## 内容

| 路径 | 说明 |
|---|---|
| `devices.tsv` | 33 机型总表：SoC、KMI、内核串、boot 大小、header 版本、os_version |
| `data/devices/<dev>.json` | 逐机型分析结果（boot 头字段、kernel/ramdisk 大小、AVB0 偏移、has_avbf、kernel 串、KMI、init_boot） |
| `data/configs/<dev>.config` | 从 `boot.img` 内核里 IKCONFIG 解出的原厂 Android 17 配置（29/33） |
| `data/exports/<dev>.txt` | 从内核 `__ksymtab` 恢复的原厂导出符号（33 份，7,246～15,713 条/机型） |
| `data/boot-tmpl/<dev>_17.0.0.{json,stub}` | 原厂 17 boot 模板（`scripts/gen-boot.py` 用） |
| `scripts/gen-boot.py` `scripts/boot-check.py` | 按模板生成/校验可刷入 boot.img |
| `tools/symalign.py` `tools/stock-exports.sh` | 导出符号对齐工具 / 从原厂 boot.img 重生成基准 |
| `tools/android17-config-delta.tsv` | 17 原厂 config 相对 16 多出的 4 个开关（逐机型） |
| `docs/android17-support.md` | 完整分析报告 |

## 关键结论

- 33 个仓坑机型 Android 17（SDK 37），KMI 仍是 android12-5.10 ~ android17-6.18，没有新 KMI。
- `boot.img` 都是 header v4、header_size 1584、page 4096，内嵌 AVB0 + AVBf footer（32/32）。
- 6 个 5.10 老机型 ramdisk 仍在 boot.img 里；其余 26 个 ramdisk=0，generic ramdisk 在 `init_boot.img`。
- 原厂 17 config **没有** `CONFIG_KSU` / `CONFIG_KSU_SUSFS` / `CONFIG_KPM` / `CONFIG_TCP_CONG_BBR3`；
  29 个带 IKCONFIG 的都有 `CONFIG_MODVERSIONS=y`。
- 16 → 17 原厂 config 只多 4 个开关：`CONFIG_IPC_NS`/`CONFIG_POSIX_MQUEUE`/`CONFIG_POSIX_MQUEUE_SYSCTL`（9 台）、`CONFIG_UDMABUF`（23 台）。
- 原厂导出符号：7,246~15,713 条/机型，共 329,774 条。

## 用法

```sh
# 按原厂 17 模板生成 boot.img
python3 scripts/gen-boot.py <Image> out.img --dev oneplus_16 --os 17.0.0
python3 scripts/boot-check.py out.img

# 与构建产物做导出符号对齐
python3 tools/symalign.py --stock data/exports/oneplus_ace5_b.txt --built Image
```
