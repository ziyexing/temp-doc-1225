# Documents.zip → GPT 可读通道（源码子集）

## 1. 源件身份（只读实测）

| 项 | 值 |
|---|---|
| 文件名 | `Documents.zip`（微信文件消息转来） |
| 字节 | **117,676,251** |
| SHA-256 | `17ea4f0cd53aee7829e6042bf983b84d33defacb549f0724d4add04aeec46b83` |
| 包内条目 | **10,670** 个文件 / 解压后 **435,822,621** 字节 |
| 顶层结构 | `wenjing/`（Vue + pnpm 单仓，含 `apps/portal`、`games/beiying`）、`wenjing-game-temp/`（空）、`WPS Cloud Files/`（WPS 本地缓存，二进制 db）、`WPSDrive/`（空）、`desktop.ini` |

## 2. 本通道包含什么（不含什么）

原 ZIP **未直接上传**（体积超出可用通道）。本通道只放可读源码子集：

- 排除：`node_modules/`（约 140MB）、`.git/`（除 `config`、`HEAD` 等元数据本体也一并排除）、`WPS Cloud Files/`（1.2MB 二进制缓存）、`desktop.ini`
- 保留：`wenjing` 工程的源码、配置、`package.json`、`pnpm-lock.yaml`、`package-lock.json`、SVG/PNG 资源
- 结果：**35 个文件 / 206,020 字节**

## 3. 载体与指纹（实测）

| 阶段 | 字节 | SHA-256 |
|---|---|---|
| tar（未压缩） | 305,664 | — |
| **tar.xz** | **38,752** | `fc78ae7ab6b1a2d8701d3852136b1c5c0809dd0aad0fd8655233c0fe69e94298` |
| base64 | 51,673 字符，切 **6 片**（每片 8,608～8,613 字符） | — |

片文件：`documents-b64-1.txt` … `documents-b64-6.txt`（raw 回读 6/6 与本地切片逐字节一致）。

## 4. 重建步骤（GPT 或任一环境均可执行）

```bash
python3 - <<'PY' > documents-src.tar.xz.b64
import urllib.request as u
base = "https://raw.githubusercontent.com/ziyexing/temp-doc-1225/main/documents-b64-%d.txt"
print("".join(u.urlopen(base % i).read().decode() for i in range(1, 7)), end="")
PY

base64 -d -i documents-src.tar.xz.b64 -o documents-src.tar.xz
shasum -a 256 documents-src.tar.xz   # 应等于 fc78ae7ab6b1a2d8701d3852136b1c5c0809dd0aad0fd8655233c0fe69e94298
tar -xf documents-src.tar.xz        # 得到 wenjing/…共 35 个文件
```

实测端到端：6 片取回拼接 → `base64 -d` 退出码 0 → 重建 **38,752** 字节 → 与本地源 `cmp` **完全相同** → `tar -xf` 得到 **35** 文件 / **206,020** 字节。

## 5. 边界声明（不得省略）

- 本通道**不是**原 ZIP 的逐字节备份：原 ZIP 的 `node_modules`、WPS 缓存均未上传，故此通道**无法**还原出原 ZIP 的 117,676,251 字节与 `17ea4f0c…` 哈希；
- 能保证的是：重建出的 `documents-src.tar.xz` 与本地“源码子集”逐字节相同（SHA 一致），解压后内容为上文所列 35 个文件；
- 每次取回都可能遇到 CDN 截断（实测出现过 1 次读到 3,451 字符的残件），重建前请先按第 4 步的 SHA 自检。
