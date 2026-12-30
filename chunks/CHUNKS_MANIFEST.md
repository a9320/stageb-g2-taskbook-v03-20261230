# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，12954 字节，SHA-256 `49003974c6023ec9c7cae174e0fc05dc1ecadfdf072665ed927f0d8546817dc3`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 17272 个字符的 base64 串；`base64.b64decode(...)` 后应为 12954 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `3a40c9124ff3f0205ab13b9b51cde25eb2c6e80dccaf6d612fb0ca5a5ec7f819` | 6000 | `322e8eb33cf2aba058bf337f3b3b2ac8632e4ede6c7a2fdee6b1545d0f6e3723` |
| `part02.txt` | 8000 | `e8b1314cd79c83b76939966de82cff2de751723dc5601116dd66fb05c005c61c` | 6000 | `df6eb7e8a885ca47090bf5c78dcdde2ac0dea80d08c034fe0e1dd2b5248c2751` |
| `part03.txt` | 1272 | `c76d27b6724bc550b25c1c0b22f6e2681642ddb5155c8dd5551b96a8bf50d5bc` | 954 | `1760c54fa98f7678149933bfa045d31a57786518b34e0b73dcb295661cd4c3a3` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "3a40c9124ff3f0205ab13b9b51cde25eb2c6e80dccaf6d612fb0ca5a5ec7f819", "decoded_bytes": 6000, "decoded_sha256": "322e8eb33cf2aba058bf337f3b3b2ac8632e4ede6c7a2fdee6b1545d0f6e3723"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "e8b1314cd79c83b76939966de82cff2de751723dc5601116dd66fb05c005c61c", "decoded_bytes": 6000, "decoded_sha256": "df6eb7e8a885ca47090bf5c78dcdde2ac0dea80d08c034fe0e1dd2b5248c2751"}, {"part": "part03.txt", "chars": 1272, "text_sha256": "c76d27b6724bc550b25c1c0b22f6e2681642ddb5155c8dd5551b96a8bf50d5bc", "decoded_bytes": 954, "decoded_sha256": "1760c54fa98f7678149933bfa045d31a57786518b34e0b73dcb295661cd4c3a3"}]
```

