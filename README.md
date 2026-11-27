# 用 Fish Audio `drama-3` 做出自然、零破音语音的实用指南

这份说明总结了用 Fish Audio `drama-3` 合成自然声线、稳定语感以及解决破音、发闷、重吸气、错读等常见问题的通用方法，同时给出 API 获取入口与最小可运行调用代码。

---

## 1. 先避开最大坑：为什么会破音、发闷、跑声？

`drama-3` 原生运行在 **44.1 kHz**（10 码本 Descript Audio Codec：1 层语义码本 + 9 层残差声学码本，见[技术报告](https://arxiv.org/abs/2610.18010)），**没有独立的声纹编码器**，参考音频会直接编成声学码本送入上下文。参考音频里的任何压缩损失、底噪、伴奏或过度响度处理，都会原样写进成品。

把下面 4 件事做到位，绝大多数破音和音色失真都会直接消失：

1. **改用无状态 `msgpack` 内联传参考，不用 `POST /model` 建持久声模**
   - 同一批参考音频，通过 `POST /model`（`train_mode=fast`）建持久声模容易把动态压扁甚至压爆破音；改为每次调用 `POST /v1/tts` 时用 `application/msgpack` 直接把原始无损 WAV 字节放进 `references`，声音动态、清晰度和音色还原度都会明显更稳，且不占声模槽位。
   - 建议每次传 **3–4 条**参考音频（单条 4–10 秒、总长 15–30 秒），音色稳定度明显高于单条参考。
2. **参考音频坚持“原生无损 + 纯干声 + 零多余处理”**
   - **格式**：保留原始采样率无损 WAV（44.1 kHz 或 32 kHz）；禁止降采样到 24 kHz，禁止转成 MP3 等有损格式。
   - **选段**：选语速平稳、吐字清晰的正常陈述或对话句；避开喊叫、尖叫、大笑、气声耳语，也避开带背景乐或广播压缩的成片切片。
   - **音量处理**：禁止做 `loudnorm` 动态响度归一化、高通滤波或任何正向提音量；仅在峰值超过 `-3.0 dBFS` 时做线性衰减压到 `-3.0 dBFS`。
   - **底噪与核对**：静音段底噪控制在 `-55 dB` 以下，每条参考配准确的逐字原文，并**亲耳听一遍**确认没有串台（混入其他说话人）或隐藏背景乐。使用社区公开 `reference_id` 前，同样先生成一句带停顿的测试句专听空白段——很多高赞公开声模客观指标很好，但句间停顿藏着明显背景乐。
3. **保留接口默认推理参数**
   - 请求体只传 `text`、`format: "wav"` 与 `references`（或核验过的 `reference_id`），保持服务端默认推理参数（官方基准默认 `temperature=0.7`、`top_p=0.7`），不要随意改写采样参数或分段参数。
4. **后处理只做单次线性音量对齐，禁用动态压缩**
   - 接口直接输出无损 `wav` 留档，避免二次有损压缩。
   - 需要统一响度或压缩分发时，算好单一固定增益值（例如目标有效电平 `-20 dBFS`、峰值封顶 `-1.5 dBFS`），用 `ffmpeg` 单步线性调音量并导出 `64kbps / 48kHz` 单声道 Opus，全程不用 `loudnorm` 和动态压缩器。

---

## 2. 如何调出自然的语感与声线

`drama-3` 支持在句子前用方括号 `[...]` 写自然语言演出提示（中、英、日均可，不要求和正文同语种）。写法越干脆，成品越自然；堆砌过多动作词反而容易翻车。

### 推荐写法

- **简短、聚焦音色与平稳语态**：每次只给 1–2 个清晰方向，例如：
  - 日常自然：`[轻松自然、语气温和地]` / `[warm, natural, conversational tone]`
  - 冷静清晰：`[清晰沉稳、从容礼貌地]` / `[calm, clear, composed voice]`
  - 柔和轻声：`[温柔舒缓、清晰平稳地]` / `[gentle, soft, steady voice]`
  - 自信干练：`[沉稳自信、节奏利落地]` / `[confident, steady, relaxed tone]`
- **展示文本与朗读文本分离（解决错读）**：遇到专有名词、多音字或外语难读汉字时，页面/字幕保留规范写法，送给 API 的 `text` 提前改成无歧义读音写法（如假名或常见同音字），能直接根治反复错读。

### 实测高频翻车写法（建议避开）

- **避免 `<whisper>` 标签和“压低声音/小声/耳语”类提示**：极易把整句变成粗糙气声底噪，放大嘶声和毛刺；需要轻柔感时，直接写“温柔、平稳、清晰”即可。
- **避免在括号里叠长串情绪和呼吸动作**：像“略带慌张、害羞又松了口气地小声说”这类组合，高频在句间诱发约 0.5 秒的刺耳重吸气，或造成句中突然变粗再跳回细声。
- **去掉句首喷气拟声词**：句首单独写一声轻哼或气音叹词，模型容易读偏并在开头带出尖锐长吸气声；直接删掉，交给括号里的语气提示表达会自然得多。

---

## 3. 批量或正式产出怎么稳住质量

即使喂入完全干净的原生无损参考，`drama-3` 单次采样仍可能偶发变响、局部发糙或漏字。正式使用建议按需叠加三步：

1. **多抽择优**：重要句子并发生成 2–3 次（如 3 抽选 1），直接避开偶发坏件。
2. **自动初筛（批量生产可选）**：
   - **峰均比（Crest Factor）+ 有效电平**：拦截被压扁、突然飙响或静音坏件。注意不要只靠传统波形削波计数，很多神经网络合成破音峰值低于 `0 dBFS`，传统削波检测查不出来。
   - **无参考语音质量打分**（如 TorchAudio `SQUIM_OBJECTIVE`）：快速识别局部破音与毛刺（经验阈值：原始 WAV `PESQ >= 3.35`、`SI-SDR >= 20 dB`）。
   - **语音识别核对**（如 `faster-whisper` 计算字错率 CER）：拦截吞字、漏读、复读幻觉或把 `[...]` 提示词念出来的情况（经验阈值 `CER <= 8%`）。
3. **亲耳听检**：客观分拦不住句间 0.5 秒怪异重吸气、同音错读、轻度发闷和背景乐串音，关键音频或批次抽样务必人耳复听。

---

## 4. 去哪里获取 API（入口、计费与常见误区）

### 获取步骤

1. 注册并登录 [Fish Audio 官网](https://fish.audio/)。
2. 在 [API Keys 管理页](https://fish.audio/app/api-keys/) 创建密钥（官方指引见 [Get Your API Key](https://docs.fish.audio/developer-guide/getting-started/api-key)）。
3. 在 [Developer Billing 页面](https://fish.audio/app/developers/billing/) 给开发者 API 钱包充值（按量扣费，无强制月费）。

### 调用前必看规则

- **网页会员与 API 余额完全隔离**：网页订阅套餐（如 Plus 的月度 credits）**不能**用来抵扣 API 调用，调 API 必须在 Developer Billing 单独充值。另外网页版自建声线强制走持久声模、默认导出 MP3，只适合随手试提示词，不适合高质量批量合成。
- **按 UTF-8 字节计费**：以 `text` 的 UTF-8 字节数结算（ASCII 字符占 1 字节，常见中/日文字符占 3 字节；**方括号内的演出提示词同样计费**，重抽按次计费）。
- **官方标价（每百万 UTF-8 字节）**，最新规则以[官方价格与限流文档](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits)为准：
  - `drama-3`：标准价 **$50.00**（上线两折促销价 **$10.00**，截至 UTC 2026-12-01 08:00 / 北京时间 2026-12-01 16:00）
  - `s2.1-pro`：**$15.00**
  - `s2.1-pro-free`：**$0.00**（适合免费联调代码）
- **请求头 `model` 拼错不会报错**：漏传或拼错 `model: drama-3` 时，接口会静默回退到 `s2.1-pro` 并照常扣费。代码里务必固定模型名或做白名单校验。
- **并发与入账**：初级预付账户实时并发上限一般为 **5**（见响应头 `ratelimit-limit-concurrency`），批量任务建议控制在 `<= 4`；余额扣费通常有 30–60 秒延迟。

---

## 5. 如何调用（最小可运行示例）

### 5.1 环境准备

```bash
pip install msgpack
export FISH_API_KEY="your_api_key_here"
```

### 5.2 Python 最小示例：无状态 `msgpack` 内联参考 + `drama-3` 输出无损 WAV

> 接口流式返回的 WAV 头部长度字段有时为占位值，下面代码包含 `fix_wav_header` 原地修补头部长度字段（不重编码、不动音频采样），确保所有播放器都能正常读取时长。

```python
import os
import pathlib
import struct
import urllib.request
import msgpack

API_KEY = os.environ["FISH_API_KEY"]
MODEL = "drama-3"  # 拼错会静默回退到 s2.1-pro，务必保持准确
API_URL = "https://api.fish.audio/v1/tts"


def fix_wav_header(raw: bytes) -> bytes:
    """原地修补流式 WAV 的 RIFF/data 长度头，零重编码、不动 PCM 采样。"""
    if len(raw) < 44 or raw[:4] != b"RIFF" or raw[8:12] != b"WAVE":
        return raw
    buf = bytearray(raw)
    struct.pack_into("<I", buf, 4, len(buf) - 8)
    pos = buf.find(b"data")
    if pos != -1 and pos + 8 <= len(buf):
        struct.pack_into("<I", buf, pos + 4, len(buf) - (pos + 8))
    return bytes(buf)


def synthesize(text: str, refs: list[tuple[str, str]], out_wav: str) -> None:
    payload = {
        "text": text,
        "format": "wav",
        "references": [
            {"audio": pathlib.Path(wav_path).read_bytes(), "text": ref_text}
            for wav_path, ref_text in refs
        ],
    }

    req = urllib.request.Request(
        API_URL,
        data=msgpack.packb(payload),
        method="POST",
        headers={
            "Authorization": f"Bearer {API_KEY}",
            "Content-Type": "application/msgpack",
            "model": MODEL,
            "User-Agent": "drama3-tts-client/1.0",
        },
    )

    with urllib.request.urlopen(req, timeout=90) as resp:
        raw = resp.read()

    pathlib.Path(out_wav).write_bytes(fix_wav_header(raw))


if __name__ == "__main__":
    # 准备 3 条原生无损干声 WAV（每条 4-10 秒）以及各自准确的原文
    reference_clips = [
        ("ref1.wav", "第一条参考音频对应的准确原文。"),
        ("ref2.wav", "第二条参考音频对应的准确原文。"),
        ("ref3.wav", "第三条参考音频对应的准确原文。"),
    ]

    synthesize(
        text="[轻松自然、语气温和地] 今天天气不错，我们一会儿去楼下买杯咖啡吧。",
        refs=reference_clips,
        out_wav="output.wav",
    )
    print("Saved output.wav")
```

### 5.3 使用已有公开声线（`reference_id`）

如果不传本地参考音频，改用经亲耳核验干净（无句间背景乐）的公开 `reference_id`，直接发 `application/json` 即可：

```bash
curl -X POST "https://api.fish.audio/v1/tts" \
  -H "Authorization: Bearer $FISH_API_KEY" \
  -H "Content-Type: application/json" \
  -H "model: drama-3" \
  -d '{
    "text": "[warm, natural, conversational tone] Hello, welcome back.",
    "format": "wav",
    "reference_id": "YOUR_VERIFIED_VOICE_ID"
  }' \
  --output output.wav
```

> 快速试听也可以把 `"format"` 改成 `"mp3"`；正式留档建议用上面的 Python 脚本保存并修补无损 `wav`。

### 5.4 可选：单次线性对齐音量并导出 64kbps Opus

如果需要压缩分发体积，先按实测电平算好单一固定增益值（下面以 `-2.0 dB` 为例），一步线性导出，不要加 `loudnorm`：

```bash
ffmpeg -v error -y -i output.wav \
  -af "volume=-2.0dB" \
  -ar 48000 -ac 1 -c:a libopus -b:a 64k -vbr on \
  output.ogg
```

### 5.5 只读查询 API 余额（不扣费）

```bash
curl -s "https://api.fish.audio/wallet/self/api-credit" \
  -H "Authorization: Bearer $FISH_API_KEY"
```

---

## 6. 常见问题速查表

| 听到的毛病 | 常见根因 | 解决方法 |
| :--- | :--- | :--- |
| 整段压扁、发爆、刺耳 | 用了 `POST /model` 持久声模，或参考音频被拉高音量/动态压缩过 | 改用 `msgpack` 无状态内联原生 WAV；参考只压不拉 |
| 偶发某句突然变响、局部毛刺 | 模型单次采样偶发波动 | 重要句子多抽 2–3 次择优，批量场景加自动质检 |
| 句间出现约 0.5 秒刺耳重吸气 | 用了慌张/叹气/过长堆砌提示词、句首喷气拟声词，或参考底噪过高 | 换简短平稳提示词；删句首喷气词；剔除底噪 `> -55 dB` 的参考 |
| 声音发虚、颤音、嘶声重 | 用了 `<whisper>` 或“压低小声”提示，或参考混了耳语切片 | 停用 `<whisper>`；参考全用正常清晰陈述句 |
| 句间停顿能听到微弱背景乐 | 社区声模或成片切片本身带伴奏残留 | 改用纯干声参考；外部声模使用前专听空白停顿段 |
| 专有名词或多音字读错 | 直接送难读汉字或生僻词 | 展示字幕与朗读文本分离，朗读串改写为无歧义读音 |
| 演出提示完全没生效 | 请求头 `model` 漏传或拼错，静默回退到了 `s2.1-pro` | 检查并锁定请求头 `model: drama-3` |

---

## 参考链接

- [Fish Audio Drama 3 官方功能文档](https://docs.fish.audio/features/text-to-speech/drama-3)
- [Fish Audio `/v1/tts` 接口参考](https://docs.fish.audio/api-reference/endpoint/openapi-v1/text-to-speech)
- [Fish Audio 获取 API Key 指南](https://docs.fish.audio/developer-guide/getting-started/api-key)
- [Fish Audio 价格与限流说明](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits)
- [Fish Audio Drama 3 技术报告（arXiv:2610.18010）](https://arxiv.org/abs/2610.18010)
