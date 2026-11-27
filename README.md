# 街巷的 Breeze Blue 语音插件

把 AstrBot 的文字回复自动转成 Breeze Blue 语音消息，并在朗读前去掉动作/旁白。

Fork 自 [hangdingding/AstrBot-breezetts](https://github.com/hangdingding/AstrBot-breezetts)，在此基础上加了几个实用开关。

## 安装

在 AstrBot 面板 → 插件 → 从仓库安装，填：

```
https://github.com/Jsheon2237/jiexiang-breeze-tts
```

或者把本目录放进 `data/plugins/` 后重载插件。

## 配置项

| 配置 | 默认 | 说明 |
|---|---|---|
| `api_key` | 空 | Breeze 开发者控制台创建的 `brz_` 开头密钥 |
| `voice_id` | 空 | 音色 ID，`voc_` 开头，可用 `/breeze voices 关键词` 搜索 |
| `voice_probability` | 100 | 语音概率 0-100；0 全文字，100 全语音 |
| `smart_voice` | 开 | 让模型逐条判断是否适合语音（与概率互斥） |
| `strip_actions` | **开** | 朗读前去掉 `（）`/`()` 里的动作，只念台词 |
| `voice_keywords` | 想你/晚安/抱… | 命中关键词时临时提高语音概率 |
| `keyword_boost` | 40 | 关键词加成的百分点 |
| `min_balance` | 0 | 余额低于此值不发语音，0 表示不检查 |
| `enable_cache` | **开** | 同一句话只合成一次，省钱 |
| `cache_ttl_hours` | 168 | 缓存有效期（小时） |
| `max_chars` | 1000 | 超过这个字数保持文字 |
| `keep_text` | 关 | 开启后语音和原文一起发 |

## 相对原版新增

1. **朗读时去掉动作**：括号里的动作、旁白不会被念出来；整条只有动作时退回文字。
2. **关键词加权**：说到「想你」「晚安」这类话时，更容易用语音回。
3. **余额保护**：余额低于阈值自动停用语音，避免额度用爆。
4. **合成缓存**：同文复用，省钱。
5. **失败回退**：合成失败自动改发文字，不丢消息。

## 命令

```
/breeze status        查看当前状态
/breeze voices 关键词  搜索音色
/breeze balance       查询余额
```

## 许可

沿用原项目的许可；本仓库仅为本插件的社区增强版。
