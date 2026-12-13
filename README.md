<div align="center">

<img src="assets/xiaomang_icon.png" width="76" alt="小芒 Xiaomang" />

# 🥭 小芒 (Xiaomang) — 真正替你动手干活的 Windows 桌面 AI Agent

**把重复的事，交给我动手做完。**  
能直接操作浏览器实况执行、能交付**原生可编辑 PPT / Excel / 报告**、带**桌宠人工安全闸门**与 **0-Token 流程复用** 的本地桌面智能体。

<p>
  <a href="https://github.com/sanzi8/xiaomang-releases/releases/latest"><img src="https://img.shields.io/github/v/release/sanzi8/xiaomang-releases?label=Latest%20Release&color=2563EB&style=for-the-badge" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0F172A?style=for-the-badge&logo=windows" alt="Windows x64" />
  <img src="https://img.shields.io/badge/%E6%96%B0%E4%BA%BA%2BL%E7%AB%99%E7%A4%BC%E9%81%87-500%2B500%3D1000%20%E8%8A%92%E8%B1%86-10B981?style=for-the-badge" alt="500+500=1000 Beans" />
  <img src="https://img.shields.io/badge/BYOK-%E6%94%AF%E6%8C%81%E8%87%AA%E5%B8%A6%20API%20Key-F59E0B?style=for-the-badge" alt="BYOK Supported" />
  <a href="https://linux.do"><img src="https://img.shields.io/badge/Community-LINUX%20DO-1E293B?style=for-the-badge" alt="LINUX DO Community" /></a>
</p>

<p>
  <strong>
    <a href="https://api.shgkeji.dpdns.org/v1/updates/download/v0.3.1/xiaomang_0.3.1_x64-setup.exe">🚀 国内高速直链下载（v0.3.1 Windows 安装包）</a>
    &nbsp;&nbsp;·&nbsp;&nbsp;
    <a href="https://github.com/sanzi8/xiaomang-releases/releases/latest">📦 GitHub Releases 下载</a>
    &nbsp;&nbsp;·&nbsp;&nbsp;
    <a href="https://github.com/sanzi8/xiaomang-releases/issues">💬 反馈与建议 (Issues)</a>
  </strong>
</p>

</div>

---

## ✨ 为什么不是又一个“聊天套壳”？

| 痛点 | 普通 AI 聊天工具 | 🥭 小芒 (Xiaomang) |
| :--- | :--- | :--- |
| **网页实操** | 只能给你写步骤，还得自己点 | **内置实况舞台直接操作真实浏览器**：逛网页、比选信息、填表发消息全自动，全程可视化 |
| **安全控制** | 要么干不了活，要么乱操作吓人 | **人工审批闸门 + 右下角桌宠实时接力**：登录/滑块自动暂停，关键决策弹窗邀你一键拍板 |
| **办公交付** | 只吐 Markdown 文本或不能改的死图 | **交付原生可编辑 `.pptx` / `.xlsx` / `.docx` / `.pdf` / 离线 HTML**，且交付前自动跑 **VLM 逐页视觉终审** |
| **重复成本** | 每次重复跑都要重新烧 Token | **教小芒跑通一次，一键存为 0-Token 复用模板**，后续批量复跑免大模型额度 |
| **上手门槛** | 自己配 Python、装依赖、找 Key | **Windows 独立安装包开箱即用**：新人免配置领 **500 芒豆** + **LINUX DO 登录再送 500 = 1,000 芒豆**，用爽随时切自有 API（零绑定） |

---

## 🎬 实测演示一：真实浏览器全自动执行 + 桌宠安全闸门 + 0-Token 复用

> **一句自然语言指令** → 自动读取本地简历 → 逛岗位、比选 JD、发送个性化打招呼语 → **主动发现简历期望职位偏差，通过桌宠弹窗邀你拍板** → 同意后自动检索职位库改好简历 → **一键存为 0-Token 免额度复用模板**。

![小芒真实浏览器自动化与0-Token模板复用演示](assets/boss_demo.gif)

> 🎥 想要 **30fps 1340×838 高清原片**？点击观看 / 下载：[boss_demo_hd.mp4 (26.37s · 1.05 MB)](assets/boss_demo_hd.mp4)

### 关键差异化画面实拍

#### 1. 安全门禁 + 桌宠多选弹窗（不擅自做决定，关键节点邀你拍板）
![主动发现期望职位偏差与桌宠审批闸门](assets/still_human_gate_pet.png)

#### 2. 个性化打招呼 + 自动修改期望职位 + 一键存 0-Token 模板
![自动发打招呼语与0-Token模板复用对比](assets/still_greeting_and_voflow.png)

---

## 🎨 实测演示二：未知图片识别 → 中途插队纠偏 → VLM 逐页审稿 → 原生可编辑 9 页 PPT

> **拖入一张没有任何文字标注的角色图**，一句话要求 *“这是什么东西？帮我做一个给小朋友介绍的 PPT”* → 多模态视觉自动扫描特征 → **任务执行中途支持随时插队补充指令（安全检查点无缝接棒）** → 实时联网核实官方设定 → **交付前自动调用 VLM 对每一页做视觉排版质检（`QA_VERDICT: PASS`）** → PowerPoint 直接打开验货，**文字、矢量插画、卡片布局 100% 原生可编辑**。

![小芒多模态识图与9页原生可编辑PPT交付演示](assets/ppt_demo.gif)

> 🎥 想要 **30fps 1320×830 高清原片**？点击观看 / 下载：[ppt_demo_hd.mp4 (26.17s · 1.43 MB)](assets/ppt_demo_hd.mp4)

### 办公交付铁证实拍

#### 1. 一句话拖图下单 → PowerPoint 原生可编辑验货（非死图，文本框与字体可直接修改）
![一句话指令到PowerPoint原生可编辑PPT对比图](assets/still_prompt_to_ppt_compare.png)

#### 2. 交付前 VLM 逐页视觉终审自检（自动排查排版遮挡、空图与内容契合度）
![交付前VLM逐页视觉审稿PASS实拍](assets/still_vlm_qa_pass.png)

#### 3. 成品 9 页《奶龙是谁》儿童科普 PPT 精选 4 页实拍（手机端放大依然清晰可读）
![9页儿童科普PPT精选4页实拍](assets/still_ppt_slides_showcase.png)

---

## 🎁 双轨自由切换：500 + 500 芒豆免配置体验 · 随时切自有 API（BYOK）

小芒**本体永久免费**，不设登录墙、不强制绑定云端套餐：

- **免配置开箱体验**：打开「小芒云端」即可免费领取新人 **500 芒豆**；**LINUX DO 社区用户（TL1+）** 点击「用 LINUX DO 登录」可**额外叠加再领 500 芒豆（500 + 500 = 1,000 芒豆）**，零折腾直接跑通旗舰多模态与视觉审稿；
- **用爽自由切自有 Key（BYOK）**：进入「系统设置 → 模型服务」，一行填入自己的 DeepSeek / 阿里云百炼 / 火山方舟 / 智谱 / 硅基流动 / 中转 API 或本地 Ollama，**完全自主掌控成本、零锁定**。

![小芒云端500+500芒豆与自定义API双轨对比](assets/still_cloud_and_byok.png)

---

## 📦 内置「常用模板中心」+ 0-Token 网页复用

内置多套高频办公、数据图表、PDF/发票处理、多源调研与本地自动化实战模板，同时支持把你自己跑通的网页流程加密沉淀为**免大模型额度**的个人一键流程：

![小芒常用模板中心](assets/still_templates_hub.png)

---

## ⚡ 2 分钟开箱上手

### 1. 下载安装（Windows 10 / 11 x64）
- **国内高速直链（推荐）**：[xiaomang_0.3.1_x64-setup.exe](https://api.shgkeji.dpdns.org/v1/updates/download/v0.3.1/xiaomang_0.3.1_x64-setup.exe)
- **GitHub Releases 官方页**：[查看全部版本与更新日志](https://github.com/sanzi8/xiaomang-releases/releases/latest)

> 安装包已内置独立运行环境与 Ed25519 自动签名更新，无需手动装 Python / Node.js / 浏览器驱动。

---

## 🛡️ 隐私与安全红线

- **数据留在本机**：你的本地文件、浏览器 Cookie 登录态与自定义 API Key 均通过 Windows DPAPI 加密，只保存在你自己的电脑上；
- **人机协同闸门**：涉及账号登录、滑块验证、外发消息或高危文件/命令操作时自动暂停，经你人工确认后才放行；
- **全过程可审计**：左侧每一步工具调用与右侧实况舞台画面均可点击「回放此帧」核验。

---

## 🤝 社区与友情链接

- **[LINUX DO](https://linux.do)** — 真诚、友善、团结、专业，共建你我引以为荣的开源与 AI 技术社区（小芒已接入 [LINUX DO Connect](https://connect.linux.do) 社区认证）

---

<div align="center">

**觉得好用请顺手点个 ⭐ Star 支持一下！**  
遇到任何 Bug、想要新场景模板，或者想提交你的实测反馈，欢迎直接来 [Issues](https://github.com/sanzi8/xiaomang-releases/issues) 或 [LINUX DO](https://linux.do) 交流。

</div>
