# 对话军师 V1.8.5 正式版

读取当前聊天后，按设置生成 1–6 条不同思路的候选回复，提供选句分析、人物记忆、单句分析和多语言支持。是否复制、填入和发送由你决定。

## 下载

- [下载 V1.8.5 正式版 APK](https://github.com/Jacky381897524/duihua-junshi/releases/download/v1.8.5/duihua-junshi-V1.8.5.apk)
- [V1.8.5 发布说明、SHA-256 校验文件与第三方许可](https://github.com/Jacky381897524/duihua-junshi/releases/tag/v1.8.5)
- [所有历史版本](https://github.com/Jacky381897524/duihua-junshi/releases)

版本号：V1.8.5（版本码 77）；Android 11+、ARM64。

## 本版变化

- 内置 OpenRouter · Jev 改用 `/api/v1/decisions`，继续使用 `typesafe/jev-1.13`。升级后保留已有密钥，可在模型设置中点「测试判断连接」验证。
- 更新 12 家预置服务商的推荐模型。「选择推荐模型」可查看预置选项，「刷新模型」按当前密钥获取服务商目录。升级会保留已选模型。
- 改进视觉模型筛选和部分新模型的请求参数，保留 DeepSeek 短回复的耗时优化。
- 连接页和诊断日志分别显示悬浮窗权限、应用内开关、系统无障碍设置和服务连接状态，方便排查授权后浮窗仍未出现的问题。

## 第一次使用

1. 连接聊天悬浮窗：按指引允许悬浮窗权限，在系统无障碍列表启用“对话军师”，返回确认服务已连接。
2. 配置判断、回复和视觉模型：选择服务商、填写自己的密钥、选择模型，建议测试连接，再点“保存并返回”。指引本身不发起模型测试请求。
3. 在聊天应用打开一个对话，点击顶部胶囊或悬浮图标，再点“读取信息”；候选生成后可复制或填入草稿，发送由你操作。
4. 其他开关按需选择。关闭候选恢复时，面板固定保留最后一次读取的候选及判断；开启后才按昵称恢复各对象的候选。

顶部胶囊默认开启。模型服务需自行配置，用量按服务商规则计费。不同手机权限页面可能不同。

## 版本展示图

以下含用户提供的实操截图和早期功能示意图。部分图片标注 V1.7.0 或 V1.7.3，展示历史版本界面；当前行为以 V1.8.5 为准。旧图中的“好感度”功能已移除，候选条数现可设置。

<table>
<tr>
  <td align="center"><img src="https://github.com/user-attachments/assets/819debf2-2332-4cff-b362-8ea08403abf5" alt="候选回复与建议 · 历史实操截图" width="220" /><br /><sub>候选回复与建议 · 历史实操截图</sub></td>
  <td align="center"><img src="https://github.com/user-attachments/assets/b6f8ae21-0901-4d0f-b0c5-1a68b655efa2" alt="六条候选、复制与填入 · 历史实操截图" width="220" /><br /><sub>六条候选、复制与填入 · 历史实操截图</sub></td>
  <td align="center"><img src="https://github.com/user-attachments/assets/1a591343-f2dc-4a85-8e45-92f0ae283950" alt="回复风格设置 · 历史界面" width="220" /><br /><sub>回复风格设置 · 历史界面</sub></td>
</tr>
<tr>
  <td align="center"><img src="https://github.com/user-attachments/assets/d02b7d2c-68eb-411c-b0e7-9c8f5928e04a" alt="六条候选与选句分析" width="220" /><br /><sub>六条候选与选句分析</sub></td>
  <td align="center"><img src="https://github.com/user-attachments/assets/02e059aa-b30d-4681-b4d8-c675882d5395" alt="三类知识来源协同" width="220" /><br /><sub>三类知识来源协同</sub></td>
  <td align="center"><img src="https://github.com/user-attachments/assets/59780ef9-8555-491e-b461-e8c5a4441837" alt="默认、祛味与真实表达模式 · 旧版示意" width="220" /><br /><sub>默认、祛味与真实表达模式 · 旧版示意</sub></td>
</tr>
<tr>
  <td align="center"><img src="https://github.com/user-attachments/assets/777d9359-f8bc-44d6-b611-a83b461aa5f1" alt="双方记忆与关系依据 · 旧版示意" width="220" /><br /><sub>双方记忆与关系依据 · 旧版示意</sub></td>
  <td align="center"><img src="https://github.com/user-attachments/assets/8864d0f9-97c1-4fa7-9231-6a1fa8f8bba2" alt="群聊目标与聊天时间" width="220" /><br /><sub>群聊目标与聊天时间</sub></td>
  <td align="center"><img src="https://github.com/user-attachments/assets/d66be1f0-7996-41b7-a3c7-4f5d6a9dd247" alt="双语候选与中文建议" width="220" /><br /><sub>双语候选与中文建议</sub></td>
</tr>
<tr>
  <td align="center"><img src="https://github.com/user-attachments/assets/be9f78b1-f9ea-4985-a5a3-7d2ab3d4bea1" alt="多平台入口与顶部胶囊" width="220" /><br /><sub>多平台入口与顶部胶囊</sub></td>
  <td align="center"><img src="https://github.com/user-attachments/assets/1c720530-2286-42ef-b54c-ecda39511240" alt="对象缓存与用量优化" width="220" /><br /><sub>对象缓存与用量优化</sub></td>
  <td align="center"><img src="https://github.com/user-attachments/assets/3eccb34b-6458-4e3d-b21e-ef2ad0bd5efc" alt="外语分析与单句快捷分析" width="220" /><br /><sub>外语分析与单句快捷分析</sub></td>
</tr>
</table>

## 闭源发行与验证

V1.5.0 起的自研更新以闭源二进制方式发布，范围包含界面与设置。V1.8.5 发行标签及 GitHub 自动生成的 Source code 归档只含发行文档与第三方许可，不包含可构建的新版本源码。历史公开内容和第三方既有权利不受影响。

本版 658 项核心测试、25 项配置测试、release 构建、R8 混淆、签名、版本信息及 ARM64 原生库 16 KB 对齐检查通过。vivo X300 上无障碍服务断开的原因仍待真机验证。客户端混淆和资源保护不能保证绝对不可逆向。

第三方版权与许可见 [LICENSES](https://github.com/Jacky381897524/duihua-junshi/tree/v1.8.5/LICENSES) 和发布附件 THIRD-PARTY-LICENSES.zip。
