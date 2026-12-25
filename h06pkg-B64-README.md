# H06 证据包 · base64 分片（给只读文本通道的复核方）

用途：外部复核方拿不到二进制下载通道时，用这 6 个文本分片重建证据包全部内容。

## 分片（按此顺序取，共 4 个逻辑片）

| 序 | 文件 | 字节 | 说明 |
|---|---|---|---|
| 1 | h06pkg-b64-1.txt | 10,029 | 10,028 base64 字符 + 末尾 1 个 LF |
| 2 | h06pkg-b64-2.txt | 10,028 | |
| 3a | h06pkg-b64-3a.txt | 5,014 | |
| 3b | h06pkg-b64-3b.txt | 5,014 | 3a+3b 组成第 3 片（合计 10,028） |
| 4a | h06pkg-b64-4a.txt | 5,014 | |
| 4b | h06pkg-b64-4b.txt | 5,014 | 4a+4b 组成第 4 片（合计 10,028） |

base64 总长 40,112 字符（含空白无效，解码时会被忽略）。

## 重建步骤

```python
import base64, hashlib, urllib.request

base = "https://raw.githubusercontent.com/ziyexing/temp-doc-1225/main/"
names = ["h06pkg-b64-1.txt","h06pkg-b64-2.txt","h06pkg-b64-3a.txt",
         "h06pkg-b64-3b.txt","h06pkg-b64-4a.txt","h06pkg-b64-4b.txt"]

b64 = ""
for n in names:
    with urllib.request.urlopen(base + n) as r:
        b64 += r.read().decode()

raw = base64.b64decode(b64)   # 换行会被忽略
print(len(raw), hashlib.sha256(raw).hexdigest())
# 应为 30084 / d58fa249787fd134eec115ec66c000598d830b91b6ddefb91ab9cf21736af7d9
open("pkg.tar.xz","wb").write(raw)
```

```bash
tar -xf pkg.tar.xz
shasum -a 256 -c SHA256SUMS.txt    # 应 12/12 OK
python3 scripts/h06_verify.py .     # 需将 data/*.json 平铺到根目录后再运行
```

## 已校验的指纹

- 承载文件 `pkg.tar.xz`：30,084 字节 / SHA-256 `d58fa249787fd134eec115ec66c000598d830b91b6ddefb91ab9cf21736af7d9`
- 内容对应原件 `INV-D07-H06-原始材料独立复算证据包-v1.0.zip`：43,997 字节 / SHA-256 `d1b7814dcc8410afc2bf19d5ff6c8726fce17801d832cb9124c8f058a5674cb4`
- `pkg.tar.xz` 由该 ZIP 解压后 13 个文件原字节打 tar 再 xz -9 得到；内层文件用 `SHA256SUMS.txt` 逐件校验（12 条，全部 OK）
- 注意：ZIP 容器本身不可由 tar.xz 逐字节还原（ZIP 含时间戳与条目顺序），能逐字节核验的是**包内 13 个文件**，以 `SHA256SUMS.txt` 为准
- 6 个分片均已与服务端逐字节比对（cmp 0 差异）；拼接后 base64 解码结果与源 `pkg.tar.xz` `cmp` IDENTICAL
