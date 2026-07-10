## Task: Twitter Dataset Analysis (Team Project)

### 1) 数据与分工要求
- **数据集**：使用课程提供的 Twitter 数据集（包含 **20 位作者/账号**）。
- **团队一致性**：你需要**下载该数据集**，以便团队成员可以运行相同分析。
- **作者选择**：
  - 可以**复现老师示例作者**（Barack Obama）作为用例
  - 或者从 20 位作者中**选择不同作者**进行对比/扩展分析

### 2) 示例用例（老师做过的方向）
- 以 **Barack Obama** 为示例账号，分析其语言特征与 Twitter 发文行为（linguistics + Twitter behavior）。
- 老师在数据集上做了 **11+ 种分析**，包括但不限于：
  - **Tweets volume**：推文量/发文频率
  - **Sentiment trends**：情绪趋势变化
  - **Most likes**：点赞最多的推文
  - **Language distribution**：语言分布
  - **Hashtag frequency / word clouds**：标签频率与词云
  - **Average likes**：平均点赞
  - **Tweet length distribution**：推文长度分布
  - **Sentiment category**：情绪类别统计
  - **User similarity**：用户相似度分析（重点）

### 3) 你需要做什么（可选路径）
- **复现实验**：可以完全复现老师已做的分析（exact experiments）。
- **扩展分析/加入检查**：在复现基础上增加更多指标、异常检查或质量检查（integrate checks）。
- **跨作者对比**：将同一套分析应用到另一个作者（例如 CNN 频道）并做对比。
  - 说明：不同账号可能出现“内容被屏蔽/封禁”等情况，需要在分析中体现可见性/数据差异对结果的影响。

### 4) 为什么强调“用户相似度”
- 基于**用户行为**与**用户情绪**的相似度分析，对 **anomaly detection（异常检测）** 很重要。
- 直觉：如果某个账号是 **bot**，那么其“邻居账号/相似账号”也更可能是 bot ——因此需要做 **User similarity**。

### 5) 建议交付物（写报告/展示用）
- 选择的作者（或作者对比列表）与选择理由
- 复现的分析清单（从 11+ 项中选哪些）与结果图/表
- 至少一个“扩展/检查”项（例如：可见性异常、情绪突变检测、相似账号聚类等）
- 结论：与异常检测相关的发现（重点围绕 sentiments + similarity）