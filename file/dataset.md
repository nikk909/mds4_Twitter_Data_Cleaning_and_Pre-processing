## Dataset Source

- Link: https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/JBXKFD

## Original description (English)

This Dataset was gathered by crawling Twitter's REST API using the Python library tweepy 3.
This dataset contains the tweets of the 20 most popular twitter users (with the most followers) whereby retweets are neglected. These accounts belong to public people, such as Katy Perry and Barack Obama, platforms, YouTube, Instagram, and television channels shows, e.g., CNN Breaking News and The Ellen Show.
Consequently, the dataset contains a mix of relatively structured tweets, tweets written in a formal and informative manner, and completely unstructured tweets written in a colloquial style. Unfortunately, the geocoordinates were not available for those tweets.
This Dataset has been used to generate research paper under title "Machine Learning Techniques for Anomalies Detection in Post Arrays".
Crawled attributes are: Author (Twitter User), Content (Tweet), Date_Time, id (Twitter User ID), language (Tweet Language), Number_of_Likes, Number_of_Shares.
Overall: 52543 tweets of top 20 users in twitter.

## 中文简介（对应说明）

- **采集方式**：使用 Twitter REST API，通过 Python 库 Tweepy（v3）爬取获得。
- **数据对象**：粉丝量最高的 20 个 Twitter 账号的**原创推文**（不含转发/retweets）。
- **账号类型**：公众人物（如 Katy Perry、Barack Obama）、平台官方（YouTube、Instagram）、媒体/栏目（CNN Breaking News、The Ellen Show）。
- **文本风格**：既包含较正式的资讯类内容，也包含口语化、非结构化表达。
- **地理信息**：不包含地理坐标（geocoordinates unavailable）。
- **规模**：共 **52,543** 条推文（20 个账号合计）。
- **相关研究**：论文 *“Machine Learning Techniques for Anomalies Detection in Post Arrays”* 使用过该数据集。

## 字段说明（Crawled attributes）

| 字段名（原文） | 中文释义 | 说明 |
|---|---|---|
| Author (Twitter User) | 发布作者 | 发布该推文的账号（screen name） |
| Content (Tweet) | 推文正文 | 推文的完整文本内容 |
| Date_Time | 发布时间 | 推文发布的日期与时刻 |
| id (Twitter User ID) | 用户唯一 ID | 账号的固定数字 ID |
| language (Tweet Language) | 推文语言 | 文本语种标识 |
| Number_of_Likes | 点赞数 | 该推文获得的点赞总量 |
| Number_of_Shares | 转发数 | 该推文被转发的总量 |

## 账号级统计（配套汇总表含义）

- **Screen_Name**：账号昵称
- **#Tweets**：该账号在本数据集中采集到的推文条数
- **Time span (in days)**：该账号本次采集推文覆盖的时间跨度（天）

## 账号统计（20 个账号）

| Screen_Name | #Tweets | Time span (days) |
|---|---:|---:|
| TheEllenShow | 3147 | 662 |
| jimmyfallon | 3123 | 1231 |
| ArianaGrande | 3104 | 613 |
| YouTube | 3077 | 411 |
| KimKardashian | 2939 | 603 |
| katyperry | 2924 | 1598 |
| selenagomez | 2913 | 2266 |
| rihanna | 2877 | 1557 |
| BarackObama | 2863 | 849 |
| britneyspears | 2776 | 1548 |
| instagram | 2577 | 456 |
| shakira | 2530 | 1850 |
| Cristiano | 2507 | 2407 |
| jtimberlake | 2478 | 2491 |
| ladygaga | 2329 | 894 |
| Twitter | 2290 | 2593 |
| ddlovato | 2217 | 741 |
| taylorswift13 | 2029 | 2091 |
| justinbieber | 2000 | 664 |
| cnnbrk | 1842 | 183 |