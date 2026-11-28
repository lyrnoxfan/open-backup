<p align="center">
  <h1 align="center">Open Backup</h1>
  <p align="center">把 Git 仓库的完整历史自动备份到你的 WebDAV，随时可离线恢复。</p>
  <p align="center">
    <img alt="language" src="https://img.shields.io/badge/language-JavaScript-yellow">
    <img alt="license" src="https://img.shields.io/badge/license-MIT-green">
    <img alt="runtime" src="https://img.shields.io/badge/runtime-Cloudflare%20Workers-orange">
    <img alt="ci" src="https://img.shields.io/badge/CI-GitHub%20Actions-blue">
  </p>
</p>

## 简介

Open Backup 是一个开源的仓库备份工具，提供两种相互独立的实现：基于 GitHub Actions 的定时备份工作流，以及基于 Cloudflare Workers 的流式转发备份服务。它把指定仓库的完整 git 历史（全部分支与标签）打包压缩后上传到你自己的 WebDAV，便于随时离线恢复。所有凭据都通过 Secrets / 环境变量注入，不落在代码里。

## ✨ 功能特性

- **完整历史备份**：Actions 版用 `git bundle` 打包全部分支与标签，包含完整提交历史，可直接 `git clone` 恢复。
- **双实现可选**：GitHub Actions（cron 定时、附带校验与清单）与 Cloudflare Worker（流式转发、按份数保留）按需选择。
- **可靠传输**：上传前做 gzip 压缩，规避部分 WebDAV 服务对小型裸二进制的拒收问题；Worker 版通过 `PROPFIND` / `DELETE` 执行保留策略。
- **随包清单**：Actions 版每次备份附带 `.manifest.json`，记录源仓库、HEAD 提交 SHA、全部 ref 与文件 sha256，便于事后核对。
- **凭据隔离**：PAT / WebDAV 账号 / SSH key 均通过 GitHub Secrets 或 Cloudflare 环境变量注入。
- **只增不删（Actions 版）**：旧备份永不删除，保留策略自行掌控。

## 🧱 技术栈 / 架构

- **语言**：JavaScript（Cloudflare Workers ES Module）
- **CI / 调度**：GitHub Actions（YAML + Bash），`schedule` cron 触发
- **部署**：Wrangler / Cloudflare API（`deploy_worker.py`）
- **存储**：任意兼容 WebDAV 的服务（PUT / PROPFIND / DELETE）
- **脚本**：Python 3（生成 manifest、部署 Worker）

两种实现的流程：

```
GitHub Actions:
cron 触发 → 校验配置 → checkout 完整历史 → git bundle --branches --tags
  → gzip -9 → PUT 到 WebDAV（非 2xx 判失败）

Cloudflare Worker:
cron / 手动触发 → 拉取 GitHub tarball → 流式 PUT 到 WebDAV
  → PROPFIND 列举 → 删除超出 KEEP 份数的旧备份
```

## 🚀 快速开始

### 方案一：GitHub Actions 定时备份

1. Fork 本仓库。
2. 在 Settings → Secrets and variables → Actions 中配置：
   - **Variables**：`BACKUP_SOURCE_OWNER`（被备份仓库的所有者）、`WEBDAV_URL`（`https://` 开头的 WebDAV 目录）
   - **Secrets**：`BACKUP_SSH_KEY_ASTROPAGES`（目标仓库只读 deploy key 私钥）、`WEBDAV_USER`、`WEBDAV_PASS`
3. 在 `.github/workflows/backup.yml` 的 `matrix.repo` 中改为要备份的仓库名，按需调整 `cron`（默认 `0 16 * * *`，即北京时间 00:00）。
4. 到 Actions 页面手动 Run workflow 跑一次，确认上传成功。

> 缺少任一项配置，或仍是示例值（`your-username`、`example.com`），工作流会在第一步直接失败。

产物：`<repo>-YYYYMMDD-HHMM.bundle.gz` 及同名 `.manifest.json`；恢复时 `gunzip` 后 `git clone <file>.bundle`。

### 方案二：Cloudflare Worker 流式备份

1. 在 `src/index.js` 顶部修改 `OWNER`、`REPOS`、`DAV_BASE`。
2. 配置环境变量：Secrets 需 `GITHUB_TOKEN`、`WEBDAV_PASS`（可选 `TRIGGER_KEY`）；普通变量 `WEBDAV_USER`、`KEEP`（默认 `4`）。
3. 部署（二选一）：

   ```bash
   # 方式 A：Wrangler
   wrangler deploy

   # 方式 B：Cloudflare API 脚本
   python3 deploy_worker.py <account_id> <script_name> src/index.js
   ```

4. 手动触发：`GET https://<worker>/run?key=<TRIGGER_KEY>`。

产物：`<repo>-YYYYMMDD.tar.gz`，每个仓库仅保留最近 `KEEP` 份。

## 📂 目录结构

```
open-backup/
├── .github/workflows/backup.yml   # GitHub Actions 定时备份工作流
├── src/index.js                   # Cloudflare Worker 备份实现
├── deploy_worker.py               # 通过 Cloudflare API 部署 Worker
├── wrangler.toml                  # Wrangler 配置（cron、变量）
└── README.md
```

## 📄 许可 / 致谢

本项目以 MIT License 发布。备份频率、保留策略与存储位置请按自身情况配置；仓库 Secrets 的真实值请勿提交进代码。
