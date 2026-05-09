# paseo-cli

[paseo](https://github.com/getpaseo/paseo) 的精简定制 fork —— **只为 VPS daemon 场景**做减法 + 加自家 provider。

## 为什么有这个项目

原版 paseo CLI 0.1.70 在 2 核 / 3.6GB 的小 VPS 上：

- 安装 833 MB
- `paseo ls --json` 单次 16-25 秒
- daemon 启动加载一堆用不到的 module（语音 ML 模型 / Mistral / Google / AWS Bedrock SDK）
- 每次升级要手工删一遍这些大件

而且上游迟迟不接 Gemini provider，等不及。

**这个 fork 解决两件事：**

1. **瘦身** —— 砍掉 desktop / mobile / 语音 / 不用的 model SDK
2. **自定义 provider** —— Gemini 先做，后续按需加

Mac 客户端 [`cnaron/paseo-mac`](https://github.com/cnaron/paseo-mac) 是同思路的 SwiftUI 替代品，本仓库是它的服务端搭档。iOS 暂用上游 App Store 版（未来可能也自建）。

## 跟原版的差异

| 维度 | 原版 0.1.70 | 本 fork 目标 |
|---|---|---|
| 安装大小 | 833 MB | **< 300 MB** |
| `paseo ls` 启动 | 16-25 秒 | **< 8 秒** |
| daemon RSS | 145 MB | **< 130 MB** |
| Electron desktop | ✅ | ❌ 删 |
| Expo mobile | ✅ | ❌ 删 |
| 语音 / 听写 (onnx + sherpa) | ✅ | ❌ 删 |
| Provider | claude + codex + 多家 SDK 占位 | claude + codex + **Gemini** |

## 设计原则

1. **VPS 友好优先** —— 磁盘 / 内存 / 启动延迟是核心 KPI，任何改动不能让这三个数字倒退
2. **协议兼容** —— Mac/iOS 客户端不用知道这是 fork，配对、重连、relay 协议跟上游一致（包括 PR #767 `useTls` 和 PR #774 `:443 → wss`）
3. **保守跟进上游** —— 不主动盯 commit，按月看 release notes，只接纳 daemon 协议 / agent 编排 / 安全相关的改动；UI / mobile / 语音的更新直接 skip
4. **改动留痕** —— 自家定制 commit 用 `fork:` 前缀（如 `fork: drop sherpa-onnx`），rebase 时 `git log --grep=^fork:` 一眼能找全所有定制点

## Roadmap

| Phase | 目标 | 状态 |
|---|---|---|
| **0** | clone monorepo、删 4 个用不到的 workspace、build 通过、tarball 装到 VPS 替换 0.1.70 | ⏳ 待开始 |
| **1** | 删 fat deps（onnxruntime / sherpa / mistral / google / aws-sdk），改 import 让 voice 优雅降级，install < 300 MB | 待 |
| **2** | 加 Gemini provider（用新 `@google/genai` SDK），CLI 加 `paseo run --provider gemini` | 待 |
| **3** | 月度 rebase upstream，Gemini 持续维护 | 持续 |

实施细节、决策依据、上游兼容点见 [`CLAUDE.md`](./CLAUDE.md)。

## 安装到 VPS

> Phase 0 完成后填充。届时流程大致：
>
> ```bash
> # mini 上 build
> cd /Users/cc/Public/Project/paseo-cli/packages/cli
> bun pm pack
> # → 输出 paseo-cli-0.x.y.tgz
>
> # 拷贝到 VPS 并安装
> scp paseo-cli-0.x.y.tgz cc:~/
> ssh cc 'npm i -g ~/paseo-cli-0.x.y.tgz && paseo restart'
> ```

## 警告

- **非官方 fork**，不保证跟 upstream 100% 协议一致
- 协议依赖**观察 + 单元测试**，不依赖官方文档
- 自用项目，不接 issue / PR
- 跟 [`cnaron/paseo-mac`](https://github.com/cnaron/paseo-mac) 同等"protocol fragility"风险 —— 上游协议小改动可能静默打破

## License

AGPLv3（继承自上游 `getpaseo/paseo`，`LICENSE` 文件 verbatim 拷贝）。
