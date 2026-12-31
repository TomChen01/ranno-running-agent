# Ranno · California running routes

**By [Hongyi (Tom) Chen](https://github.com/TomChen01)**　/　Private preview　/　[中文介绍](STORY.zh-CN.md)

[![Two runs from the same Berkeley start. The gentler route adds 14 metres of distance but saves about 27 metres of climbing.](media/berkeley.svg)](https://tomchen01.github.io/ranno-running-agent/)

**[Compare three Berkeley mornings →](https://tomchen01.github.io/ranno-running-agent/)**　·　**[Replay a 5K by the bay →](https://tomchen01.github.io/ranno-running-agent/demo/)**

Both examples run in your browser. Switch between English and Chinese. No account, location permission or AI key needed.

## Why I built it

I like to run before breakfast. While I was an exchange student at UC Berkeley, I learned that two four-kilometre runs could feel completely different. A turn into the hills could use up the energy I meant to save for the day. Before sunrise I had another question. How much would I know about the light on an unfamiliar street before I got there?

I wanted to see those trade-offs **before tying my shoes**. That idea became Ranno.

> I have half an hour. Leave five minutes for stops. I run at 6:00/km. Avoid stairs and bring me back to the UC Berkeley stop.

| Run | Distance | Est. climb | Signals | Near mapped lamps | Longest gap in records |
| --- | ---: | ---: | ---: | ---: | ---: |
| Loop | 4.15 km | 50.8 m | 6 | 56.5% | 1,194 m |
| Gentle hills | 4.17 km | 23.5 m | 10 | 96.5% | 59 m |
| Prefer mapped lamps | 4.09 km | 39.0 m | 3 | 95.6% | 59 m |

I’d take the second route on an easy morning. I’d double back and pass four more signals, but cut the climb by more than half. If I wanted a loop, I’d pick the third. In the [interactive comparison](https://tomchen01.github.io/ranno-running-agent/), drag the distance slider to follow each trace and see where the missing lamp records begin.

The percentages measure distance within 35 m of a lamp in Berkeley’s municipal inventory. A gap can mean missing data. A listed lamp can be out.

## What would you give up for another mile by the water?

[![Pier 39 waterfront comparison. Route A stays along the shore for 4.84 km. Route B covers 5 km with 63 percent by the shore.](media/waterfront.svg)](https://tomchen01.github.io/ranno-running-agent/demo/)

**[Play the Pier 39 comparison →](https://tomchen01.github.io/ranno-running-agent/demo/)**　The shorter route gives up 159 m in total distance and gains 1.67 km by the water. Both options move the start about three metres west and avoid mapped stairs.

## What runners can do in the private preview

- Describe a run in English or Chinese, or plan as a guest with the form.
- Choose a departure window and pace, avoid mapped stairs, and compare the climb, signals, water stops and return time.
- Review a proposed change of start before accepting it. Save a route in the browser or export GPX for a compatible watch.

**How far does it work?** We tested one town in each of California’s 58 counties with three requests per town. Of 174 requests, 153 returned a route directly. The remaining 21 offered a change of start. This fixed December 2026 test checks route planning. It cannot establish coverage at every address or verify access on the ground.

Lighting, terrain and facilities can be incomplete. Ranno does not certify a route’s safety or confirm live conditions. The two interactive examples replay recorded results. The live planner remains in private preview.

## Credits and use

Hongyi Chen proposed the original idea and independently developed the California edition, rewriting nearly all the application logic. Yubo Fan contributed to the original Google AI hackathon prototype.

Route data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0. [Mapzen Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) supply terrain estimates. Lamp records come from the [City of Berkeley](https://services1.arcgis.com/IYiCpZoSIq9lAxi8/arcgis/rest/services/Streetlight_View/FeatureServer/0).

[Showcase terms](LICENSE) · [Earlier MIT notice](MIT-NOTICE.txt)
