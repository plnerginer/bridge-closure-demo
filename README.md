# Zwolle road closure explorer

**[Open the interactive demo →](https://plnerginer.github.io/bridge-closure-demo/)**

The map opens on road 13014 in Zwolle. Start with **Change**, then switch between **Baseline** and **Closure** to see how passenger flow shifts. Select **Fit impact** for the wider diversion pattern or choose any road in the ranking.

| Training 3 Economic scenario | Result |
| --- | ---: |
| Road sections | 13,531 |
| Closed road | 13014 |
| SCORE on closed road | 12,823.37 → 0 |
| Sections gaining flow | 142 |
| Other sections losing flow | 90 |
| No net change | 13,298 |

Road 12970 gains 10,336.10 SCORE. Search for its ID to inspect the baseline and closure values.

### How to read the map

The browser displays a precomputed NetworkFlowChange export from ArcGIS Pro. The Economic travel mode uses fixed travel costs. Orange marks net gains, blue marks net losses and red marks the closed section. Width represents magnitude. SCORE measures modelled passenger flow. Summing road values counts the same trip on multiple sections.

The training case does not estimate queues, vehicle counts or live traffic. Selecting a road inspects its result. To compare another closure, run it in ArcGIS Pro and choose **Open GeoJSON** with the corresponding WGS84 NetworkFlowChange export.

For offline use, download [index.html](./index.html) and open it in a recent browser. The file embeds the supplied scenario and uses no external map services.
