<div align="center">

# 初创轮组品牌 · 飞碳 FitLite

**飞碳 FitLite 轮组防伪与追溯系统 · 2026.10–2026.12**

<p>
  <a href="#中文案例">中文</a> &nbsp;·&nbsp; <a href="#english-case-study">English</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Type-Commercial_Case_Study-111827?style=flat-square" alt="Case Study" />
  <img src="https://img.shields.io/badge/Status-Pre_Release-B45309?style=flat-square" alt="Status" />
  <img src="https://img.shields.io/badge/Stack-MiniProgram_%C2%B7_Python_%C2%B7_Node.js-0F766E?style=flat-square" alt="Stack" />
</p>

</div>

> **隐私与资产说明**：本仓库仅作脱敏商业案例与系统架构展示；**不含任何公司实拍产品图片、宣传概念图、生产批次数据或业务源码**。已完成开发与预发布验证。

---

## 小程序启动加载动画 / Launch Splash Design

<div align="center">
  <img src="assets/launch_splash.svg" alt="FitLite Mini-Program Launch Splash Animation" width="88%" />
  <br />
  <sub><b>小程序设计风格由本人确定并主导</b>：采用风洞水平基准线 + 同轴轨道环 + 竞技橙（<code>#E84D1C</code>）扫光弧线的极简动效语言。</sub>
</div>

## 系统架构 / System Architecture

<div align="center">
  <img src="assets/fitlite_architecture.svg" alt="FitLite Three-Tier System Architecture" width="100%" />
</div>

---

<a id="中文案例"></a>

## 中文案例

### 1. 业务痛点

高端碳纤维公路车轮组面临仿冒品流通、工厂批次贴标易错、质检出库与终端售后脱节的问题。项目目标是搭建一套轻量、工厂一线易上手、且尽量少采集用户隐私的“一轮一码”全链路系统。

### 2. 全栈开发与三端联调

我负责小程序交互设计，借助 AI 编程工具开发 Python 发码桌面端、Node.js 后端和微信小程序。工厂按批次生成编码，打印前解码自检并双人复核。员工在小程序完成质检和出库，消费者通过同一编码验真。本阶段完成了预发布环境中的流程验证。

- **小程序设计风格主导**：独立确定整体极简工业风设计语言、版式审美、启动加载动效（如上图矢量复现）及消费者/员工双视角交互调性。
- **工厂 Windows 桌面发码端**：基于 `Python + WebView + PyInstaller` 打包，支持建批发码、双人复核、二维码生成后解码自检、**TSC TTP-244 Pro（TSPL 指令）热敏打印机直连打标**，以及自动更新检查。
- **后端与数据库（Node.js 20 + MySQL 8.0）**：完成 **V1 → V2 数据库结构升级迁移与 ETL 脚本**；鉴权侧严格走微信 `jscode2session` + 服务端 JWT 校验，拒绝信任客户端明文传入的 `x-wx-openid`。
- **微信小程序端**：兼顾消费者（扫码验真、个人绑定、交互式 3D 展示）与内部员工（质检定级、残次作废、出库扫描）双视角。
- **隐私最小化与工程规范**：取消非必要手机号采集，扫码验真不暴露前任车主信息；配套 GitHub Actions 桌面安装包自动构建与提交前密钥扫描（`lint-secrets.mjs`）。

---

<a id="english-case-study"></a>

## English Case Study

### Problem

Carbon-fiber road-bike wheelsets require reliable unit-level authenticity without introducing complex factory workflows or unnecessary personal-data collection.

### Solution (Design Direction + Three-Tier Platform)

- **Mini-Program Design & Visual Direction**: Independently determined the minimalist industrial design language, launch splash animation (vector-recreated above), and dual-role (consumer/staff) interaction tone.
- **Factory Desktop Issuer (Windows)**: `Python + WebView + PyInstaller` app handling batch issuance, dual-person review, QR decode self-checks, direct **TSC TTP-244 Pro (TSPL)** thermal label printing, and auto-update checks.
- **Cloud Backend & MySQL 8.0**: `Node.js 20` CloudRun service featuring **V1 → V2 schema migration/ETL** and hardened `jscode2session` + server-side **JWT** authentication (never trusting client-supplied `x-wx-openid`).
- **WeChat Mini Program**: Dual-role interface for consumers (authenticity check, ownership binding, interactive 3D showcase) and staff (QC grading, scrap/void, outbound scanning).
- **Privacy & CI/CD**: Eliminated non-essential phone-number collection, prevented prior-owner leakage, and automated Windows release builds with pre-commit secret linting via GitHub Actions.

---

<div align="center">
  <sub>Author: Yu Jilie (Peking University) · <a href="mailto:2601210535@stu.pku.edu.cn">2601210535@stu.pku.edu.cn</a> · <a href="https://github.com/guaibei">github.com/guaibei</a></sub>
</div>
