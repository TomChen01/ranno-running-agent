# Ranno

**See the climb before you turn the corner.**

Ranno plans running routes in California. Give it a starting point, a time or distance, and one thing you’d change about your usual run. Compare the hills, check where streetlight records run out, or see how much of the route stays by the water.

[Explore Ranno](https://tomchen01.github.io/ranno-running-agent/) · [Berkeley](https://tomchen01.github.io/ranno-running-agent/berkeley/) · [Pier 39](https://tomchen01.github.io/ranno-running-agent/demo/) · [中文介绍](STORY.zh-CN.md)

## A hill looks flat on a map.

I’m Tom. During my exchange at UC Berkeley, I liked running before the day got busy. I could set aside 25 minutes and work out how far I’d get. What I couldn’t tell at a glance was how hard the run home would feel.

In Berkeley, one turn can put you at the foot of a long climb. Before sunrise, a different detail mattered just as much. If I took an unfamiliar street back, how far would I go without knowing whether there were lights?

I built Ranno to answer those questions while I still had the choice to take a different street.

[![Campus loop and gentler out-and-back from UC Berkeley. The gentler run adds 14 metres and saves 27 metres of climbing.](media/berkeley.svg)](https://tomchen01.github.io/ranno-running-agent/berkeley/)

### The last kilometre changed my mind.

Start at the UC Berkeley stop. Run at 6:00/km, avoid mapped stairs and get back in 25 minutes. Here are three plans from the same place.

| Route | Distance | Est. climb | Signals passed | Near recorded lamps | Longest gap |
| --- | ---: | ---: | ---: | ---: | ---: |
| Campus loop | 4.15 km | 50.8 m | 6 | 56.5% | 1,194 m |
| Gentler out-and-back | 4.17 km | 23.5 m | 10 | 96.5% | 59 m |
| Loop near lights | 4.09 km | 39.0 m | 3 | 95.6% | 59 m |

The first loop ends with 1.19 km where the city inventory shows no lamp within 35 m of the path. There may be campus lights missing from the records. Even a listed lamp could be out. On a dim morning I’d take the gentler route and accept four more signals, or wait for daylight.

### What if the best part of a 5K is the view?

[![Two runs from Pier 39. One stays by the shore, the other reaches five kilometres.](media/waterfront.svg)](https://tomchen01.github.io/ranno-running-agent/demo/)

In San Francisco, one route follows the pier while the other heads inland at 1.58 km. Taking the pier saves 159 m overall and adds 1.67 km by the water. Both plans start about three metres west of the original point. [Follow the two runs from Pier 39 →](https://tomchen01.github.io/ranno-running-agent/demo/)

## Where you can use it

These two bilingual examples work without a login or your location. The full planner is in **private preview**. Guests in the preview can plan a run, inspect a suggested change of start, save routes locally and export GPX. The conversational planner supports English and Chinese.

We tested 384 starts in 16 California cities, with eight residential intersections, eight streets near schools and eight near parks per city. For a 25-minute run at 6 min/km avoiding mapped stairs, 343 starts yielded a qualifying return route within 50 m of the pin. At 129 of the 384 starts, at least half the route was within 35 m of recorded lamps. Records cannot confirm whether a light is on.

In a separate test of one fixed town in each of 58 counties, 10 routes reached the same lamp threshold, counting first alternatives that need approval. Neither sample predicts coverage at a particular address.

## Credits

Tom proposed Ranno and independently built and maintains the California edition, rewriting nearly all the application logic. Yubo Fan contributed to the original Google AI hackathon prototype.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0. Elevation from [Mapzen Terrain Tiles](https://registry.opendata.aws/terrain-tiles/). Berkeley example based on the [City of Berkeley streetlight inventory](https://services1.arcgis.com/IYiCpZoSIq9lAxi8/arcgis/rest/services/Streetlight_View/FeatureServer/0). Routes are illustrative and conditions can change.

[Showcase terms](LICENSE) · [Original MIT notice](MIT-NOTICE.txt)
