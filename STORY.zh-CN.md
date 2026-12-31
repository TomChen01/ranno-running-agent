# Ranno

**转弯之前，先看见那段坡。**

Ranno 帮你在加州规划跑步路线。告诉它从哪儿出发、有多少时间、今天想怎么跑。你能比较几条路线的爬升，找到缺少路灯记录的那段街，也能看看少跑一点能换来多长的海岸线。

[认识 Ranno](https://tomchen01.github.io/ranno-running-agent/#zh) · [伯克利晨跑](https://tomchen01.github.io/ranno-running-agent/berkeley/#zh) · [旧金山海岸](https://tomchen01.github.io/ranno-running-agent/demo/#zh) · [English](README.md)

## 地图上，坡也只是一条线。

我是 Tom。在伯克利交换的时候，我喜欢趁清晨出去跑一圈。留出 25 分钟，按平常的配速一算，大概能跑四公里。唯独有件事，光看里程我算不出来。

回去的路上，还有几个坡？

伯克利有不少这样的街。往前多跑一个路口再转弯，原本打算放松的晨跑，就得留一截体力爬坡。天还没亮透时，我也会犹豫，抄近路回去，那条不熟的街上有没有灯？

我想在还有得选的时候，就知道前面那段路是什么样。于是我做了 Ranno。

[![从 UC Berkeley 站出发，两条路线相差约 14 米，爬升相差约 27 米。](media/berkeley.svg)](https://tomchen01.github.io/ranno-running-agent/berkeley/#zh)

### 让我改主意的，是最后一公里。

从 UC Berkeley 站出发，跑 25 分钟，每公里 6 分钟，避开地图标注的台阶，再回到同一个起点。

| 跑法 | 里程 | 估算爬升 | 经过信号灯 | 靠近登记灯位 | 最长灯位空白 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 校园环线 | 4.15 公里 | 50.8 米 | 6 次 | 56.5% | 1,194 米 |
| 缓坡折返 | 4.17 公里 | 23.5 米 | 10 次 | 96.5% | 59 米 |
| 灯位较多的环线 | 4.09 公里 | 39.0 米 | 3 次 | 95.6% | 59 米 |

校园环线的最后 1.19 公里，沿路 35 米以内没有匹配到市政灯位。校园自己的灯可能没收录，登记过的灯也可能恰好坏了。天色还暗的话，我会选第二条。多经过四次信号灯，多跑约 14 米，能少爬约 27 米。或者，等天亮再走。

### 只差 159 米，值得跑满五公里吗？

[![旧金山 39 号码头两条折返路线](media/waterfront.svg)](https://tomchen01.github.io/ranno-running-agent/demo/#zh)

换到旧金山，我更在意能沿着海湾跑多久。一条路绕上栈桥，另一条在 1.58 公里处转入街区。选前者，全程少跑约 159 米，却多跑了 1.67 公里的沿岸路段。两条方案都需要把起点向西移约 3 米。[到 39 号码头比较两条路线 →](https://tomchen01.github.io/ranno-running-agent/demo/#zh)

## 现在能用到什么程度？

两个案例可以直接回放，无需登录或定位。完整规划器仍在邀请预览。进入预览后，访客可以用表单规划、确认是否接受起点调整、在本机保存路线并导出 GPX。对话规划支持中文和英文。

在加州 16 座城市，每座各选 8 个住宅区路口、8 处学校附近的街道和 8 处公园附近的街道。以每公里 6 分钟跑 25 分钟、避开标注台阶为目标，384 个起点中，343 个能直接从距选点 50 米内的位置出发，按要求跑回起点，其中 129 个至少有半程在登记灯位 35 米内。地图记录无法确认路灯是否亮着。

另保留每县一个城镇的 58 个固定起点。把需确认的首个备选也算入后，10 条晨跑路线达到同一灯位门槛。这两组样本都无法预测某个住址的情况。

## 作者与致谢

Tom 提出最初的产品构想，独立开发并维护加州版，重写了几乎全部应用逻辑。感谢 Yubo Fan 参与旧版 Google AI 黑客松原型的开发。

地图 © [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)，适用 ODbL 1.0。海拔来自 [Mapzen Terrain Tiles](https://registry.opendata.aws/terrain-tiles/)，伯克利灯位来自[市政府清单](https://services1.arcgis.com/IYiCpZoSIq9lAxi8/arcgis/rest/services/Streetlight_View/FeatureServer/0)。案例只供比较。

[展示条款](LICENSE) · [旧版 MIT 声明](MIT-NOTICE.txt)
