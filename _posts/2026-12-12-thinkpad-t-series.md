--- 
layout: post
title: "ThinkPad T-series performance over time"
permalink: /thinkpad-t-series
tags: tech
---

![Picture of ThinkPad T14](/assets/thinkpad.png)

I've owned a few different laptop brands through the years but I keep coming back to the Lenovo ThinkPad T-series. It's a robust and utilitarian product line that is possibly the most popular business laptop worldwide.

The older models were also famed for being highly repairable and modular, and you could easily add and swap out RAM and hard disks. That changed with the T490 in 2019 where they moved towards a more integrated design: half the RAM was soldered (all of it on later AMD models) and the swappable battery was removed. Just as I was thinking of switching to a Framework laptop, the repairability from the T14 Gen 5 onwards improved again.

### CPU benchmark

Since the T-series is such a long-running brand, it's a decent gauge of CPU performance over time, showing the general trend of multi-thread performance massively improving since 2011 (almost 10x) with more modest gains in single-thread performance (about 3x).

![Bar chart of PassMark multi-thread and single-thread scores for ThinkPad T-series models from T420 to T14 Gen 7](/assets/thinkpad2.png)

The numbers are based on the user-reported [PassMark CPU Benchmark](https://www.cpubenchmark.net/), using the CPU that Lenovo listed as the cheapest variant of each model, as there wasn't data for best-selling ones.

#### Data (cheapest CPUs)

| Model | Year | Cheapest CPU | Cores / threads | Multi-thread PassMark | Single-thread PassMark |
|---|---|---|---|---:|---:|
| T420 | 2011 | Core i5-2410M | 2C / 4T | 1,959 | 1,206 |
| T430 | 2012 | Core i5-3210M | 2C / 4T | 2,464 | 1,516 |
| T431s | 2013 | Core i5-3337U | 2C / 4T | 2,094 | 1,275 |
| T440 | 2013 | Core i3-4010U | 2C / 4T | 1,666 | 898 |
| T440p | 2013 | Core i3-4000M | 2C / 4T | 1,804 | 1,268 |
| T450 | 2015 | Core i3-4030U | 2C / 4T | 1,870 | 1,015 |
| T460 | 2016 | Core i3-6100U | 2C / 4T | 2,614 | 1,314 |
| T460p | 2016 | Core i5-6300HQ | 4C / 4T | 4,668 | 1,784 |
| T470 | 2017 | Core i3-7100U | 2C / 4T | 2,720 | 1,366 |
| T470p | 2017 | Core i5-7300HQ | 4C / 4T | 5,078 | 1,944 |
| T480 | 2018 | Core i3-8130U | 2C / 4T | 3,520 | 1,839 |
| T490 | 2019 | Core i5-8265U | 4C / 8T | 5,784 | 2,010 |
| T495 | 2019 | Ryzen 3 PRO 3300U | 4C / 4T | 5,780 | 1,879 |
| T14 Gen 1 (Intel) | 2020 | Core i5-10210U | 4C / 8T | 6,021 | 2,097 |
| T14 Gen 1 (AMD) | 2020 | Ryzen 3 PRO 4450U | 4C / 8T | 9,329 | 2,293 |
| T14 Gen 2 (Intel) | 2021 | Core i5-1135G7 | 4C / 8T | 9,281 | 2,591 |
| T14 Gen 2 (AMD) | 2021 | Ryzen 3 PRO 5450U | 4C / 8T | 10,645 | 2,736 |
| T14 Gen 3 (Intel) | 2022 | Core i5-1235U | 10C / 12T | 12,399 | 3,041 |
| T14 Gen 3 (AMD) | 2022 | Ryzen 5 PRO 6650U | 6C / 12T | 16,144 | 3,055 |
| T14 Gen 4 (Intel) | 2023 | Core i5-1335U | 10C / 12T | 13,736 | 3,238 |
| T14 Gen 4 (AMD) | 2023 | Ryzen 5 PRO 7540U | 6C / 12T | 17,487 | 3,409 |
| T14 Gen 5 (Intel) | 2024 | Core Ultra 5 125U | 12C / 14T | 16,641 | 3,223 |
| T14 Gen 5 (AMD) | 2024 | Ryzen 5 PRO 8540U | 6C / 12T | 18,219 | 3,610 |
| T14 Gen 6 (Intel) | 2025 | Core Ultra 5 225U | 12C / 14T | 17,691 | 3,550 |
| T14 Gen 6 (AMD) | 2025 | Ryzen AI 5 PRO 340 | 6C / 12T | 19,234 | 3,755 |
| T14 Gen 7 (Intel) | 2026 | Core Ultra 5 325 | 8C / 8T | 18,907 | 3,745 |
| T14 Gen 7 (AMD) | 2026 | Ryzen 5 PRO 215 | 6C / 12T | 18,030 | 3,653 |

#### Data (most expensive CPUs)

| Model | Year | Most expensive CPU | Cores / threads | Multi-thread PassMark | Single-thread PassMark |
|---|---|---|---|---:|---:|
| T420 | 2011 | Core i7-2640M | 2C / 4T | 2,426 | 1,466 |
| T430 | 2012 | Core i7-3520M | 2C / 4T | 2,856 | 1,727 |
| T431s | 2013 | Core i7-3687U | 2C / 4T | 2,635 | 1,589 |
| T440 | 2013 | Core i7-4600U | 2C / 4T | 2,716 | 1,633 |
| T440p | 2013 | Core i7-4900MQ | 4C / 8T | 6,215 | 2,015 |
| T450 | 2015 | Core i7-5600U | 2C / 4T | 2,981 | 1,742 |
| T460 | 2016 | Core i7-6600U | 2C / 4T | 3,411 | 1,770 |
| T460p | 2016 | Core i7-6820HQ | 4C / 8T | 6,738 | 1,929 |
| T470 | 2017 | Core i7-7600U | 2C / 4T | 3,705 | 1,991 |
| T470p | 2017 | Core i7-7820HQ | 4C / 8T | 7,155 | 2,113 |
| T480 | 2018 | Core i7-8650U | 4C / 8T | 6,171 | 2,093 |
| T490 | 2019 | Core i7-10710U | 6C / 12T | 9,137 | 2,261 |
| T495 | 2019 | Ryzen 7 PRO 3700U | 4C / 8T | 7,194 | 1,948 |
| T14 Gen 1 (Intel) | 2020 | Core i7-10610U | 4C / 8T | 6,533 | 2,198 |
| T14 Gen 1 (AMD) | 2020 | Ryzen 7 PRO 4750U | 8C / 16T | 14,489 | 2,442 |
| T14 Gen 2 (Intel) | 2021 | Core i7-1185G7 | 4C / 8T | 9,856 | 2,745 |
| T14 Gen 2 (AMD) | 2021 | Ryzen 7 PRO 5850U | 8C / 16T | 16,599 | 2,863 |
| T14 Gen 3 (Intel) | 2022 | Core i7-1280P | 14C / 20T | 20,083 | 3,310 |
| T14 Gen 3 (AMD) | 2022 | Ryzen 7 PRO 6850U | 8C / 16T | 20,542 | 3,202 |
| T14 Gen 4 (Intel) | 2023 | Core i7-1370P | 14C / 20T | 19,732 | 3,480 |
| T14 Gen 4 (AMD) | 2023 | Ryzen 7 PRO 7840U | 8C / 16T | 24,379 | 3,675 |
| T14 Gen 5 (Intel) | 2024 | Core Ultra 7 165U | 12C / 14T | 16,708 | 3,269 |
| T14 Gen 5 (AMD) | 2024 | Ryzen 7 PRO 8840U | 8C / 16T | 23,875 | 3,639 |
| T14 Gen 6 (Intel) | 2025 | Core Ultra 7 265H | 16C / 16T | 33,955 | 4,331 |
| T14 Gen 6 (AMD) | 2025 | Ryzen AI 7 PRO 350 | 8C / 16T | 24,032 | 3,872 |
| T14 Gen 7 (Intel) | 2026 | Core Ultra X7 368H | 16C / 16T | 33,547 | 4,026 |
| T14 Gen 7 (AMD) | 2026 | Ryzen AI 7 PRO 450 | 8C / 16T | 25,112 | 3,989 |
