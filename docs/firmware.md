# Audi MMI versions and cluster navigation

Start with the number on the screen. The **MMI** is the infotainment unit. The **instrument cluster** sits behind the steering wheel. Each has its own software version, and a phone app can change what appears on either screen.

| I want to… | Start here |
|---|---|
| Identify my software | [Read the installed version](#which-number-should-i-report), [search for J285](#how-do-i-search-for-instrument-cluster-software) or [separate the train and MU number](#what-if-the-train-and-mu-appear-on-one-line) |
| Check a version in myAudi | [Read a combined version](#versions-with-dots-and-an-optional-suffix) and [distinguish it from an update target](#why-do-q3-drivers-see-0203-and-0213) |
| Compare similar cars | [Read a bulletin](#reading-a-us-bulletin), [compare older systems](#older-mmi-systems-and-cluster-displays) or [look up the same number on different models](#when-two-cars-show-the-same-number) |
| Understand a route display | [Compare phone reports](#reading-a-phone-report), [identify the map](#what-if-i-can-see-directions-but-no-phone-map) or [check the next turn and lane guidance](#can-the-cluster-show-lanes-without-the-next-turn) |
| Check P3853 and P4398 | [See the settings side by side](#navigation-settings), [review the bench setup](#what-i-checked) or [run a local comparison](#read-your-own-configuration-locally) |
| Share evidence | [Send a version](https://github.com/al0x99/audi-mmi-cockpit/issues/new?template=version.yml), [report a route](https://github.com/al0x99/audi-mmi-cockpit/issues/new?template=navigation.yml) or [contribute a record](#contribute-a-record) |

## What changed between P3853 and P4398?

**P4398 has settings for sending CarPlay turn instructions to the instrument cluster and head-up display.** The same configuration sets `altScreen` to `false`. A turn arrow between the dials can come from route guidance data while the phone draws its map on the centre screen.

This comparison covers two European MHI3 packages. It cannot tell you which software to install. A four-digit number alone does not identify a package.

## Reading the model index

The [model index](https://al0x99.github.io/audi-mmi-cockpit/models/) contains **306 records across 47 model names**. A record can cover several models. The selector also offers nine more specific model codes and **All models**.

Selecting a year hides the 65 records with no model year. To see the three [Q3 FJ readings in myAudi](#why-do-q3-drivers-see-0203-and-0213), choose [Q3 FJ](https://al0x99.github.io/audi-mmi-cockpit/models/#model=Q3+FJ) and **All years**. For the two [package inspections](https://al0x99.github.io/audi-mmi-cockpit/models/#evidence=package), leave both **All models** and **All years** selected.

For A3, Q3, RS3 and S5, the model selector also lists the codes that drivers used. [A3 8Y](https://al0x99.github.io/audi-mmi-cockpit/models/#model=A3+8Y) includes “8Y facelift”. [RS3 8Y](https://al0x99.github.io/audi-mmi-cockpit/models/#model=RS3+8Y) and [RS3 8Y.5](https://al0x99.github.io/audi-mmi-cockpit/models/#model=RS3+8Y.5) stay separate. I use the label as reported and leave records without a code under the broader model.

**Keep the prefix if you have it.** [P4398](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-P4398) finds the Q5 owner's full train, my player test on an A3 8Y cluster and the package I inspected. [4398](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-4398) also finds a 2024 A3 whose owner supplied only the number. That owner saw turn arrows and distances in the cluster and head-up display. My [bench test](#the-p4398-player-on-an-a3-cluster) used a virtual USB drive and measured the music player.

[Searching for 3853](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-3853) finds three media part numbers. I inspected the European MHI3 package [8W0 906 961 BA](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-8W0906961BA). In [bulletin 2069112/1, pages 1 and 3](https://static.nhtsa.gov/odi/tsbs/2023/MC-10232044-0001.pdf#page=3), Audi of America lists [8W0 906 961 BB](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-8W0906961BB) for the MHI3 group and [8W0 906 961 AT](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-8W0906961AT) for the MPR3 group. The bulletin covers specified US models and model years. It gives no result for a second phone map.

**Looking up update media?** Enter the full part number, including the final letters. `8W0906961BB`, `8W0 906 961 BB` and `8W0-906-961-BB` all give the same link. A single letter counts as a complete suffix. Leave off all the letters at the end to browse a family locally. Check the installed version on the MMI separately.

| Evidence | What it establishes |
|---|---|
| Owner report | What one driver saw with their hardware and apps |
| Version only | Software a driver identified on a particular model, with no cluster navigation result |
| Bench result | What ran on the stated emulated hardware |
| Package settings | Values in local files, including whether a field was missing |
| Audi bulletin | Models, years, installed software or media references in one revision |
| Audi OTA notice | A version Audi planned to deliver over the air for specific models and markets |
| Audi announcement | Features Audi announced for a vehicle platform and market |
| Open question | A setup someone asked about, with no confirmed outcome |

The [JSON data](models/records.json) keeps these records separate. `region` refers to the software or market in the source. When missing, the market is unknown. A package-only record has an empty `models` list. A shorter software number stays in `version` even if another car with that number has a known `train`.

For bench results, `benchTopic` records whether I tested navigation or media. Only navigation tests appear in the [route table](https://al0x99.github.io/audi-mmi-cockpit/navigation/#reports).

**Why does P4212 also show up as 1177?** Drivers of a [2018 A4 B9](https://github.com/luka-dev/mib2q-carplay-rgi/issues/22#issuecomment-8100803780), [2018 A5 Sportback](https://github.com/congobg/Audi_WiFi_SmartPhone_AltScreen/issues/35) and [2019 Q5 FY](https://github.com/yuedizhibo/MHI2Q-CarPlay-AltScreen/issues/80) (along with later A4, Q7 and SQ5 reports) each gave the full train [`MHI2Q_ER_AUG22_P4212`](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MHI2Q_ER_AUG22_P4212) and the separate software number [`MU 1177`](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MU1177). All six reports identify software only. I have no cluster route result for these cars.

Search for `1177` to match either field. Add `MU` to restrict the search to records with an explicit `muVersion`. I only add that field when a source gives it. In the two MHI3 manifests I checked, the MU numbers do match the last four digits of the train.

### Can the train number rise while the MU number falls?

Yes. One [2018 A5 Sportback in Canada](https://github.com/luka-dev/mib2q-carplay-rgi/issues/102) went from `MHI2Q_US_AUG22_P4246` with **MU 1320** to `MHI2Q_US_AUG22_P5087` with **MU 1316**. The two numbers changed in opposite directions. A [Brazilian A4](https://github.com/luka-dev/mib2q-carplay-rgi/issues/118) went from P4212 with MU 1177 to P5092 with MU 1329. In that case both increased.

In the [model index](https://al0x99.github.io/audi-mmi-cockpit/models/), enter both numbers as shown on the same unit. The search accepts `P4246 / MU 1320`, `P4246 (MU1320)` or the [full train with MU](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MHI2Q_US_AUG22_P4246/MU1320). Each result must contain both values. A report that gives only the train cannot match a pair.

| Software train | MU number | Models in these reports |
|---|---|---|
| [MHI2Q_CN_AUG22_P1002](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MHI2Q_CN_AUG22_P1002/MU1002) | 1002 | A4L |
| [MHI2Q_CN_AUG22_K1004](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MHI2Q_CN_AUG22_K1004/MU1003) | 1003 | S4, S5 |
| [MHI2Q_JP_AUG22_P1017](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MHI2Q_JP_AUG22_P1017/MU1017) | 1017 | S4 |
| [MHI2Q_ER_AUG22_P4212](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-P4212/MU1177) | 1177 | A4, A5, Q5, Q7, SQ5 |
| [MHI2Q_US_AUG22_P4246](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-P4246/MU1320) | 1320 | A5, S5, Q5, SQ5 |
| [MHI2Q_US_AUG22_P5087](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-P5087/MU1316) | 1316 | A5, S5, Q5, SQ5, Q7 |
| [MHI2Q_ER_AUG22_P5092](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-P5092/MU1329) | 1329 | A4, A5, S4, S5 |

The [A4s on P5092](https://al0x99.github.io/audi-mmi-cockpit/models/#model=A4&version=P5092%2FMU1329) include a [2018 car with a virtual cockpit](https://github.com/luka-dev/mib2q-carplay-rgi/issues/118) and a [2019 car with analogue gauges](https://github.com/congobg/Audi_WiFi_SmartPhone_AltScreen/issues/46). A shared software pair cannot establish which hardware is fitted or which maps the factory software can display.

### What if the train and MU appear on one line?

The [owner of a Chinese-market S4](https://github.com/Allemon/mib2-carplay-rgi-altscreen/issues/4) wrote `MHI2Q_CN_AUG22_K1004_MU1003`. Paste that whole string into the [model index](https://al0x99.github.io/audi-mmi-cockpit/models/). The search keeps the `K` and separates [K1004 from MU 1003](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MHI2Q_CN_AUG22_K1004/MU1003). Copy the address to share the pair.

The [2019 A4L](https://al0x99.github.io/audi-mmi-cockpit/models/#a4l-cn-p1002) shares the `MHI2Q_CN_AUG22` prefix but reads P1002 and MU 1002. A [2018 S4](https://al0x99.github.io/audi-mmi-cockpit/models/#s4-jp-p1017) uses the JP prefix and reads P1017 and MU 1017. I counted that car once. The same driver gave the same pair in [issue 74](https://github.com/kamgurgul/mib2q-carplay/issues/74) and [issue 75](https://github.com/kamgurgul/mib2q-carplay/issues/75). These readings identify software only.

### Can two Q2s show MU 1325 with different software trains?

Yes. [MU 1325](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MU1325) appears with two different trains on the Q2. An SQ2 owner also reported the second pair.

| Car | Full train on the MMI | MU |
| --- | --- | --- |
| [2019 Q2](https://github.com/chefranov/mhi2-au37x-carplay/issues/37) | [MHI2_ER_AU276_P5088](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-P5088/MU1325) | 1325 |
| [Q2](https://github.com/chefranov/mhi2-au37x-carplay/issues/93) and [SQ2](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/issues/272) | [MHI2_ER_AU276_P5154](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-P5154/MU1325) | 1325 |
| [2019 A3 8V](https://github.com/congobg/Audi_WiFi_SmartPhone_AltScreen/issues/15) | [MHI2_ER_AU37x_P5089](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-P5089/MU1326) | 1326 |

To compare cars, copy the train from the **5F infotainment unit**. In [one Q2 scan](https://github.com/chefranov/mhi2-au37x-carplay/issues/66), 5F shows `MHI2_ER_AU276_P5088`. The string `EV_DashBoardFPKAU37X` belongs to the **17 instrument cluster**. Using that second label to look up the MMI would point you to the wrong group.

You can also search by the part before the last underscore. Compare [Q2 and SQ2 (MHI2_ER_AU276)](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MHI2_ER_AU276), [a Japanese Q2 (MHI2_JP_AU276)](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MHI2_JP_AU276) and [A3, S3 and RS3 8V (MHI2_ER_AU37x)](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MHI2_ER_AU37X). The [RS3 owner](https://github.com/mib2h/mib2h-cluster-map/issues/329) gave P5089 without an MU reading, so the RS3 appears under [P5089](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-P5089) and drops out when you add MU 1326.

Some owners used third-party software or adapters. I keep those cars under **Version only**. If a navigation search finds no route report, try a model and a full train, a short code or an MU number. The link to the software records keeps your model selection.

### Are P0901 and P0902 from the same MMI train?

The [Q2 owner](https://github.com/chefranov/mhi2-au37x-carplay/issues/104#issuecomment-7846075145) reported `MHI2_TW_AU276_P0901`. The [2018 A3 owner](https://github.com/chefranov/mhi2-au37x-carplay/issues/126) initially knew only MU 0902, then [confirmed the full train](https://github.com/chefranov/mhi2-au37x-carplay/issues/126#issuecomment-8280052317) as `MHI2_JP_AU37x_P0902`. Both the market and the code before the last underscore differ.

Search [AU276](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-AU276) for the Q2, Q2L and SQ2 readings across markets. Search [AU37x](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-AU37X) for the A3, S3 and RS3. To narrow that down, compare [two 2018 A3s](https://al0x99.github.io/audi-mmi-cockpit/models/#model=A3+8V&year=2018&version=AU37X). The [other A3](https://github.com/chefranov/mhi2-au37x-carplay/issues/127) shows P4203 and MU 1168. The train suffix alone cannot tell you the MU reading.

### Did the Japanese A3 show a phone map on P0902?

The [owner’s follow-up](https://github.com/chefranov/mhi2-au37x-carplay/issues/126#issuecomment-8281953804) describes a 2018 A3 8V with third-party display software. With the iPhone connected by cable, the driver saw Google Maps and turn arrows in the Virtual Cockpit. Audi’s own map appeared with the phone disconnected.

The [software record](https://al0x99.github.io/audi-mmi-cockpit/models/#model=A3+8V&evidence=version&version=P0902) lists the train and MU number the owner read. What the factory system shows is still an open question. The [navigation search for A3 8V P0902](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=A3+8V+P0902) points to the reading until a route report is available.

### Which number should I report?

**Only have the version?** [Send the installed MMI reading](https://github.com/al0x99/audi-mmi-cockpit/issues/new?template=version.yml) and the car model. Keep the letters and leading zeros. Add the separate MU field if you can see it. There is no need to test a route or change the software.

For a route, give the **MMI version displayed in the car at the time**. Four digits are enough. Write `unknown` if you missed the reading. Keep a version from a downloaded package separate.

| Where the number came from | Example | Where it belongs |
|---|---|---|
| Centre unit, J794 (005F) | `4398` or the full train `MHI3_ER_AU_P4398` if known | MMI version in the [route report](https://github.com/al0x99/audi-mmi-cockpit/issues/new?template=navigation.yml) |
| Instrument cluster, J285 (0017) | `SW0088` on the [A3 bench](how-it-works.md) | Optional equipment details |
| Package manifest, `main.mnf` | [`1.0.17208`](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-1.0.17208) | Package settings in the index, under `packageVersion` in JSON |

Audi identifies [both units in an A3 bulletin](https://static.nhtsa.gov/odi/tsbs/2021/MC-10193254-0001.pdf#page=1) about a blank map after startup on 2017–2019 cars. A symptom on one screen alone can leave the source unclear. For example, on certain US 2019–2020 e-trons, [Audi traced an unavailable layout option in the MMI to the cluster](https://static.nhtsa.gov/odi/tsbs/2020/MC-10177410-0001.pdf#page=1).

### How do I search for instrument cluster software?

Enter [J285](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-J285) to see records with a cluster software number. Include the leading zeros when you add a version. The search accepts both `J285 0088` and `J285 SW0088`. A four-digit search on its own leaves out cluster numbers.

The [two A3 tests](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-J285-0088) used the same cluster software with different MMI interfaces. A [Q4 driver](https://github.com/aslaniar/mib3-carplay-cluster/issues/7#issuecomment-8196491707) reported [cluster 1131](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-J285-1131) alongside the MMI train `MHI3_ER_AUASUV_P3812`. These readings stay in `cluster` in the [data](models/records.json). A bulletin can instead give a `clusterTarget` without identifying the installed MMI version.

## Comparing cars and apps

### Did the maps change with the MMI?

On one [2021 e-tron 50](https://www.motor-talk.de/forum/q8-e-tron-ge-der-allgemeine-maengel-und-probleme-thread-t6638373.html?page=144#post63774348), the owner recorded the version details before and after a service visit. The software train, MMI build and media driver changed. The navigation database stayed on EU 2021.09. An [A6 driver](https://www.motor-talk.de/forum/infos-zum-tfsi-50e-bzw-tfsi-55e-t6616989.html?page=324#post72923087) reported the same train as the e-tron had before service with a different map database.

| Reading | Software train | MMI build | Navigation database |
|---|---|---|---|
| e-tron 50 before service | MPR3_ER_AU_P3385 | 33.11.2-MLB-AS-2025 | EU 2021.09 |
| Same car after service | MPR3_ER_AU_P3617 | 35.12-2110 | EU 2021.09 |
| A6 C8 TFSI e | MPR3_ER_AU_P3385 | 33.11.2-MLB-AS-2025 | EU 2025.10 |

[Compare both P3385 readings](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MPR3_ER_AU_P3385). The `2025` in the build string also appears on the car with 2021.09 maps. I keep the build up to the snapshot marker in `mmiBuild` and the map region and edition in `mapDatabase`. Search for `EU 2021.09` to see both readings from the e-tron.

An [e-tron 55 owner](https://www.motor-talk.de/forum/themenwelt-mmi-t7421112.html?page=1#post65142470) reported `MPR3_ER_AU_P3853` and MMI build `35.12-2151`. The [P3853 package I inspected](#what-i-checked) starts with `MHI3`. [The four digits](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-3853) alone cannot identify the package on that car.

### When two cars show the same number

A driver [reported 4143 on an S3 and 4318 on an A1 courtesy car](https://www.audi-sport.net/xf/threads/446760/page-2#post-3868792). I list both under **Version only** in the index. Neither appears in the navigation guide because the driver gave no result for either screen.

[Compare 4318 across models](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-4318). The other entries come from a US bulletin covering specific A4, A5, Q5 and related S and RS models. That document provides no update reference for the A1.

To share a comparison, select a model or evidence type and copy the address. You can also enter four digits, a dotted version or a bulletin number. Other searches stay out of the address. For example, [all A1 records](https://al0x99.github.io/audi-mmi-cockpit/models/#model=A1) include the courtesy car, while [A1 owner reports on 4398](https://al0x99.github.io/audi-mmi-cockpit/models/#model=A1&evidence=owner&version=4398) show only the navigation observation.

### Four reports on 4803

[Five records list 4803](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-4803), including the four cars below and an [A3 8Y Sportback driver](https://al0x99.github.io/audi-mmi-cockpit/models/#a3-4803-maps) who saw no Google Maps turns in the Virtual Cockpit. Check the app and the equipment before comparing the displays.

| Car | What the driver reported |
|---|---|
| [A5 40 TFSI](https://www.motor-talk.de/forum/mib-problem-ausfall-navigation-in-hud-sowie-diverser-assistenten-mj-2024-t8391381.html#post73000099) | [Android Auto and CarPlay](https://www.motor-talk.de/forum/mib-problem-ausfall-navigation-in-hud-sowie-diverser-assistenten-mj-2024-t8391381.html#post73005221) both gave directions in the cluster and head-up display. The driver did not name the apps. The same driver [corrected an earlier reference to 4851](https://www.motor-talk.de/forum/mib-problem-ausfall-navigation-in-hud-sowie-diverser-assistenten-mj-2024-t8391381.html?page=4#post73773691). |
| [Another A5](https://support.google.com/androidauto/thread/403111834?hl=en&msgid=416929461) | The turn area on the right of the cluster stayed blank with Google Maps 26.11.03.880475071 and Android Auto 16.4.661014-release. The head-up display result is unknown. |
| [Q8 e-tron 50](https://www.motor-talk.de/forum/e-tron-ge-firmwareuebersicht-t7346301.html?page=7#post74177938) | After moving from 4026 to 4803, CarPlay directions and album covers appeared in the cluster. This car had no head-up display. |
| [Q8 e-tron 55](https://www.reddit.com/r/etron/comments/1pfvg50/comment/nsn8jwv/) | The driver confirmed 4803 on a 2024 car in Germany. The post gives no navigation result, so it appears only in the model index. |

### What drivers saw on 4398

An [A1 driver](https://www.motor-talk.de/forum/mib3-mmi-bugs-t8346041.html?page=1#post73365657) reported arrows and distance with Google Maps and Apple Maps after moving from 3801 to 4398. Audi navigation was inactive. The same driver [mentioned CarPlay separately](https://www.motor-talk.de/forum/aktuellste-mmi-version-t7409425.html?page=20#post73365531). I left the connection for each app open. The earlier version identifies where the driver started, so a search for 3801 does not return this observation.

The [2024 RS3 report](https://www.motor-talk.de/forum/aktuellste-mmi-version-t7409425.html?page=19#post72888857) mentions Apple Maps on both the cluster and the head-up display. [Asked what appeared](https://www.motor-talk.de/forum/aktuellste-mmi-version-t7409425.html?page=19#post72889703), the driver [clarified that both showed arrows only](https://www.motor-talk.de/forum/aktuellste-mmi-version-t7409425.html?page=20#post73361299). The [2023 owner on 4430](https://al0x99.github.io/audi-mmi-cockpit/models/#rs3-4430) gave less detail about the view.

In the A3 8Y forum, a [driver comparing 3853 and 4398 on a 2021 car](https://www.motor-talk.de/forum/kartenupdate-online-t7134855.html?page=112#post72744657) described turn arrows, lane guidance and distance with Apple Maps over CarPlay and Google Maps over Android Auto. That post does not specify the full software train or exact model. I use it as context for the [settings comparison](#navigation-settings).

A [driver on 4398](https://www.reddit.com/r/Audi/comments/1sq5ftz/comment/oh9uir5/) saw the next turn with Apple Maps and Google Maps. In [a separate trial](https://www.reddit.com/r/Audi/comments/1sq5ftz/comment/oh9v14n/), Waze gave no turn information. The post asks about the A4 B9 without explicitly identifying the car, so I kept this comparison out of the model index.

### Three apps on one RS3

A driver in [Australia](https://www.audizine.com/threads/google-navigation-in-hud.1011073/#post-15231908) reported a [change from 4318 to 4853](https://www.audizine.com/threads/google-navigation-in-hud.1011073/#post-15233924). The driver then [compared three apps](https://www.audizine.com/threads/google-navigation-in-hud.1011073/#post-15234252) on a 2025 RS3 8Y.5 with Android Auto 17.2.662634. Google Maps, Waze and TomTom GO all showed arrows and distance in both the cluster and the head-up display. Lane guidance appeared with Google Maps. None of the three showed street names in the head-up display.

The [three RS3 reports on 4580](https://al0x99.github.io/audi-mmi-cockpit/models/#model=RS3&evidence=owner&version=4580) cover different setups. A [UK driver](https://www.audizine.com/threads/google-navigation-in-hud.1011073/#post-15250141) saw Waze 5.29.0.0 arrows in the right dial and head-up display over CarPlay. The driver said the MMI, iOS and Waze versions had stayed the same. A [US driver](https://www.audizine.com/threads/google-navigation-in-hud.1011073/#post-15250209) reported Apple Maps directions in the head-up display and gave no cluster result, while a [second US driver on build 3D.28-252600](https://al0x99.github.io/audi-mmi-cockpit/models/#rs3-4580-us-apps) saw Google Maps and Apple Maps in the HUD but not Waze. I left the cluster field blank for those two cars.

### What a Q4 driver saw on 4373

A Q4 e-tron driver [reported 4373 at delivery](https://www.motor-talk.de/forum/aktuelle-q4-software-t7390991.html?page=21#post73591699). Five days later, the same driver [described a Google Maps route over CarPlay](https://www.motor-talk.de/forum/aktuelle-q4-software-t7390991.html?page=24#post73630357). The cluster showed turn instructions and an arrival time. The head-up display showed neither. The report leaves the map source and full software train open.

[Compare the Q4 entries for 4373](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-4373). Alongside a Swiss 2025 Q4 e-tron 45 update reading, another driver has a China-market unit running `MHI3_AS_AUASUV_P3873` and asked about P4373. The four digits alone cannot tell us whether the cars share the same software or support a second phone map.

## Releases, campaigns and bulletins

### Why does a Q4 show 4383 after ID.S 5.6.3?

A [2024 Q4 55 Prestige owner](https://www.reddit.com/r/Audiq4/comments/1wun01a/comment/pe9nzbh/) reported the combined update **ID.S 5.6.3** and bulletin **2082958/1**. The [same driver later read 4383 and `3B.24-241618`](https://www.reddit.com/r/Audiq4/comments/1wun01a/comment/phhch8o/) in the settings. Those three labels describe different things.

| Label | What it tells you |
| --- | --- |
| ID.S 5.6.3 | A combined vehicle update. [Audi’s overview, page 2](https://static.nhtsa.gov/odi/tsbs/2026/MC-11040592-0001.pdf#page=2) lists several starting versions. The row for ID.S 4.1.x and equipment code V7B points to [2082958](https://static.nhtsa.gov/odi/tsbs/2026/MC-11036966-0001.pdf#page=2). |
| 4383 | The MMI number on this Q4 after service. The owner did not report a full software train. |
| 3B.24-241618 | The MMI build string. [Compare the Q4 and S5](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-3B.24-241618). The S5 owner reported the same string with `MHI3_US_AU_P4805`. |

On the Q4 the driver saw phone directions in the cluster without the phone map, and no directions on the windscreen. The post groups CarPlay and Android Auto together. I count one [display observation](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=Q4+4383) and leave the phone system unspecified.

[Another Q4 55 owner](https://www.reddit.com/r/Audiq4/comments/1wq0rm1/comment/pc0i10r/) read 4147 before considering service. A [Q4 45 driver in France](https://www.reddit.com/r/Audiq4/comments/1u9qhdm/q4_45_062024_latest_software_version_4145/) read 4145 and saw no Google Maps arrows on either display. These are different cars. None of the three accounts establishes a 4145 or 4147 to 4383 upgrade path.

To share a build comparison, enter the full string with its punctuation in the [model index](https://al0x99.github.io/audi-mmi-cockpit/models/) and copy the address. Check the second character. The Q4 and S5 owners wrote the letter B in `3B.24-241618`. [The e-tron S owner](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-38.24-241618) wrote the digit 8 in `38.24-241618`.

### Smartphone navigation on newer Audi platforms

On 26 November 2025, [Audi announced a hardware and software update for five model lines](https://www.audi.com/en/media-releases/updates-for-five-audi-model-series-more-emotion-comfort-and-features-in-store-16916). It describes smartphone navigation, media and calls in the virtual cockpit on updated cars for Germany. Audi says availability and timing vary in other markets.

| Platform | Models in the announcement |
|---|---|
| [PPC](https://al0x99.github.io/audi-mmi-cockpit/models/#de-ppc) | [A5 and Q5](https://www.audi.com/en/media-releases/the-new-audi-q5-suv-proven-concept-in-its-third-generation-16232) and the combustion-engine A6 |
| [PPE](https://al0x99.github.io/audi-mmi-cockpit/models/#de-ppe) | [A6 e-tron](https://www.audi.com/en/media-releases/rethinking-the-upper-mid-size-segment-the-audi-a6-e-tron-sets-standards-in-design-and-range-16120) and [Q6 e-tron](https://www.audi.com/en/the-audi-q6-e-tron-electric-mobility-on-a-new-level-15929) |

These are vehicle platforms. The announcement gives no MMI version or app-by-app description of the display. It cannot establish what an earlier A6 running 3617 or a Q5 running 4398 will show. Filter by **Audi announcement** to see both platform groups in the index.

### Versions with dots and an optional suffix

[Compare 06.02.01](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-06.02.01). This search includes reports with and without a suffix. [06.02.01/C](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-06.02.01/C) finds only reports that include `/C`. I keep the whole string in `release` in the JSON file.

An [A6 e-tron owner](https://www.reddit.com/r/etron/comments/1upx2sv/comment/ow53p93/) described a full-screen Waze map in the cluster over CarPlay. The owner was unsure of the software version, so I marked it with `releaseUncertain`. The report does not say what the centre screen showed. It leaves open whether the two displays could show different content.

A [Q5 driver](https://www.reddit.com/r/Audi/comments/1wqthyb/comment/pcmc76e/) still saw 06.02.01 after an unsuccessful attempt to install 06.11.01. The [OUT1 notice](https://static.nhtsa.gov/odi/tsbs/2026/MC-11039189-0001.pdf#page=1) lists [06.11.01/C as the update target](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-06.11.01/C) for specific 2026 and 2027 models in the US and Canada. [Audi describes a phased rollout](https://static.nhtsa.gov/odi/tsbs/2026/MC-11039189-0001.pdf#page=2). A notice cannot establish which version a car was running during a route.

[Bulletin 2083831/1](https://static.nhtsa.gov/odi/tsbs/2026/MC-11039295-0001.pdf#page=3) distinguishes the combined software already in the car from planned releases on PPC and PPE. These numbers belong to a different version system from four-digit MMI identifiers such as 4398.

### Why do Q3 drivers see 02.03 and 02.13?

Two Q3 FJ drivers checked the **Software update** section of myAudi. [One saw 02.03.00/A](https://www.motor-talk.de/forum/wo-sehe-ich-im-mmi-welche-software-version-aktuell-installiert-ist-t8635895.html#post75191828) and [the other saw 02.13.00/A](https://www.motor-talk.de/forum/wo-sehe-ich-im-mmi-welche-software-version-aktuell-installiert-ist-t8635895.html#post75191684). A [third driver saw 02.02.00/A](https://www.motor-talk.de/forum/wo-sehe-ich-im-mmi-welche-software-version-aktuell-installiert-ist-t8635895.html#post75489514) after the car had spent time at a dealership. These are app readings. The posts give no model year or North American campaign code.

For the [2026 Q3 in the US and Canada](https://al0x99.github.io/audi-mmi-cockpit/models/#model=Q3&year=2026&evidence=ota), Audi issued two over-the-air notices on the same day. The number in each notice is a target.

| Campaign | Target | Audi notice |
|---|---|---|
| [OUT2](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-OUT2) | `02.03.00/A` | [1 October 2026, revision 1](https://static.nhtsa.gov/odi/tsbs/2026/MC-11039190-0001.pdf#page=1) |
| [OUT3](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-OUT3) | `02.13.00/A` | [1 October 2026, revision 1](https://static.nhtsa.gov/odi/tsbs/2026/MC-11039191-0001.pdf#page=1) |

[Audi bulletin 2083093/3, page 4](https://static.nhtsa.gov/odi/tsbs/2026/MC-11039262-0001.pdf#page=4) accepts **either version** for group A. Group B covers specific complaints that require work at a dealership. Its target is [02.14.00/A](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-02.14.00/A). This explains why [02.03.00/A](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-02.03.00/A) appears as an app reading, an over-the-air target and a starting point for workshop service. The numbers alone cannot tell you which group applies to your car.

If you [share your version](https://github.com/al0x99/audi-mmi-cockpit/issues/new?template=version.yml), choose where you read it. Use the current version and leave out any pending offer. For combined versions the index uses `reportedIn` for the screen a driver named. `myAudi` means the phone app and `MMI` means the car. When the source is unclear I leave that field out. The bulletin's starting versions are in `installedReleases`.

### Can myAudi show a version before delivery?

Yes. Two drivers saw [06.30.01/C](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-06.30.01/C) in myAudi before they had the keys. One was waiting to collect an [A6 e-tron](https://www.motor-talk.de/forum/update-6-30-t8659030.html#post75420070). The other saw the number under **Software update** while an [S5](https://www.motor-talk.de/forum/update-mmi-auf-03-11-00-c-t8628332.html?page=5#post75436237) was awaiting delivery. Neither post includes a reading from the MMI.

After delivery, the owner of a [2027 Q6 e-tron Sportback quattro](https://www.motor-talk.de/forum/automatische-rekuperation-setzt-sich-zurueck-t8709386.html#post75841376) and a [second Q6 e-tron quattro driver](https://www.motor-talk.de/forum/automatische-rekuperation-setzt-sich-zurueck-t8709386.html#post75856061) reported the same version. They did not say where they read it. None of these four posts establishes an upgrade path from [06.11.01/C](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-OUT1) or describes phone navigation in the cluster.

If you checked both screens, use the [second reading field](https://github.com/al0x99/audi-mmi-cockpit/issues/new?template=version.yml) for the other number. Say which one you read before delivery or before an update. Leave out your VIN.

### Can I identify the software by model year?

Select **Model year** to keep records that explicitly list that year. Choose **All years** to include cars whose owners left the year out. The year refers to the car, even when the document or comment came later.

The [2026 A6](https://al0x99.github.io/audi-mmi-cockpit/models/#model=A6&year=2026) appears in two Audi documents. The [US service bulletin 2082223/4](https://static.nhtsa.gov/odi/tsbs/2026/MC-11038102-0001.pdf#page=1) lists [03.11.00/C](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-03.11.00/C). The [OUT1 notice](https://static.nhtsa.gov/odi/tsbs/2026/MC-11039189-0001.pdf#page=1) lists 06.11.01/C for certain A6 sedans. Audi documents the [03 family](https://static.nhtsa.gov/odi/tsbs/2026/MC-11040583-0001.pdf#page=3) and [06 family](https://static.nhtsa.gov/odi/tsbs/2026/MC-11039295-0001.pdf#page=3) separately. Neither target tells you which software a particular car runs or whether it qualifies for an update.

For comparison, a [2026 Q6 e-tron owner](https://www.reddit.com/r/AudiQ6/comments/1xhizes/comment/19rscepmhd4o4/) reported receiving 06.11.01 over the air. The owner gave no suffix or market. Compare the [2026 report](https://al0x99.github.io/audi-mmi-cockpit/models/#model=Q6+e-tron&year=2026&version=06.11.01) with the [2027 OUT1 listing](https://al0x99.github.io/audi-mmi-cockpit/models/#model=Q6+e-tron&year=2027&version=06.11.01%2FC). I keep the reported version as written and leave the navigation result open.

An [e-tron Sportback owner](https://www.motor-talk.de/forum/e-tron-ge-firmwareuebersicht-t7346301.html?page=2#post64550322) listed `3695` under model year 2023, then [clarified that the car was a 2022](https://www.motor-talk.de/forum/e-tron-ge-firmwareuebersicht-t7346301.html?page=2#post64550670). I used 2022 for that record. [Another driver](https://www.motor-talk.de/forum/e-tron-ge-firmwareuebersicht-t7346301.html?page=2#post64550911) explicitly reported `3801` on a 2023 e-tron.

### Reading a US bulletin

The index shows the document number and revision next to each bulletin. Search for [2079671](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-2079671) to see the revisions I recorded, or [2079671/5](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-2079671/5) for one edition. The JSON field `bulletin` includes the revision. I leave out `part` when the media table does not name the model.

**Installed** (`installed` in JSON) lists the versions a bulletin expects to find in the car. **Update target** (`targetVersion` for a bulletin) gives the destination. Both are searchable. Search for `38xx` to see a series or enter four digits for an exact version. To find a media part or a build, enter its full code. In the navigation guide, four digits can also match a model year.

* **A3 and e-tron GT, 2022–2023.** [Bulletin 2079134/2, page 2](https://static.nhtsa.gov/odi/tsbs/2025/MC-11025312-0001.pdf#page=2) lists software series 36 and 38. [Pages 7 and 8](https://static.nhtsa.gov/odi/tsbs/2025/MC-11025312-0001.pdf#page=7) separate MIB3 media by model and Sirius equipment. Search for `QV0` (without Sirius) or `QV3` (with Sirius). These are equipment codes, stored as `prCode`.
* **A4, A5 and Q5, 2024–2025.** [Compare 4014](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-4014). In October 2025, [2079671/2, page 2](https://static.nhtsa.gov/odi/tsbs/2025/MC-11025387-0001.pdf#page=2) listed 4014 only for the 2024 Q5. In June 2026, [2079671/5, page 1](https://static.nhtsa.gov/odi/tsbs/2026/MC-11034678-0001.pdf#page=1) included A4, A5 and several S and RS models. The [media table on page 6](https://static.nhtsa.gov/odi/tsbs/2026/MC-11034678-0001.pdf#page=6) names only A4, A5 and Q5. The 2025 rows for 4318 have separate production and equipment limits.
* **Q4 e-tron, 2022–2025.** [2079289/4, page 1](https://static.nhtsa.gov/odi/tsbs/2026/MC-11032159-0001.pdf#page=1) lists versions for two different modules. I indexed only the information electronics unit (005F). [Compare 3812](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-3812) with the European owner's report. Audi calls the combined update ID.S 3.8.2. The bulletin does not describe the map seen during a CarPlay route.

These are historical US references. The index omits individual vehicle ranges and repair instructions. It cannot determine eligibility or predict phone navigation behaviour.

### Which bulletin lists the 2022 S5?

A [2022 S5 owner reported 3696](https://www.reddit.com/r/Audi/comments/1u6lwa0/comment/p4b4xj0/). A [reply](https://www.reddit.com/r/Audi/comments/1u6lwa0/comment/p4dg0kr/) pointed to 2079134/4. The two US bulletins below have similar titles and the same threshold for the information electronics module (005F). Their model tables differ.

| US bulletin | What page 1 says |
|---|---|
| [2079133/4, ST37](https://static.nhtsa.gov/odi/tsbs/2026/MC-11029392-0001.pdf#page=1) | Lists [S5 for 2020–2023](https://al0x99.github.io/audi-mmi-cockpit/models/#model=S5&year=2022&version=2079133%2F4), including Cabriolet and Sportback. The Q5 and SQ7 appear in a different row for 2021–2023. |
| [2079134/4, ST37+LSR](https://static.nhtsa.gov/odi/tsbs/2026/MC-11029393-0001.pdf#page=1) | Lists [A3, S3, RS3, e-tron GT and RS e-tron GT](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-2079134/4) for 2022–2023. |

**Installed below 3900** describes a starting condition. Audi gives no exact installed version in that line. I store the exclusive limit as `installedBelow`. Searching for [3696](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-3696) finds the S5 reading and an independent Q5 question. Searching for the bulletin number finds the limit. The number 3900 is not an update target.

The [media table in 2079133/4](https://static.nhtsa.gov/odi/tsbs/2026/MC-11029392-0001.pdf#page=5) names A5 without a separate S5 entry. I left the part number out of the S5 record. The owner did not identify a market or a full train, so the report alone cannot establish that a US bulletin applies.

## Older MMI systems and cluster displays

### TT, TT RS and R8 phone displays

Why can a TT show a phone app between the dials? Audi describes [sending phone content to the TT virtual cockpit over USB](https://www.audi.com/en/the-audi-tt-and-audi-tts-until-2023-11105/infotainment-and-audi-connect-11114). On the [TT RS](https://www.audi.com/en/audi-tt-rs-coupe-and-tt-rs-roadster-until-2023-the-sporty-vanguard-of-the-model-series-6673/infotainment-and-audi-connect-6686), Audi specifically includes navigation apps on CarPlay and Android Auto. In the [R8](https://www.audi.com/en/the-audi-r8-until-2024-updated-dynamics-for-the-high-performance-sports-car-11734/the-operating-concept-the-audi-virtual-cockpit-and-the-mmi-11744), the virtual cockpit displays MMI navigation plus content. Seeing an app here does not establish that the phone can supply a second map while another screen shows CarPlay.

[Compare the three US records](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-2060264/3). Audi's [bulletin 2060264/3, page 1](https://static.nhtsa.gov/odi/tsbs/2020/MC-10185288-0001.pdf#page=1) shows a blank phone view between two visible dials. Audi describes this intermittent issue on 2019 and 2020 cars with factory software and on 2018 cars after an MMI update.

The [media table on page 2](https://static.nhtsa.gov/odi/tsbs/2020/MC-10185288-0001.pdf#page=2) lists [4M0 906 961 EK](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-4M0906961EK) for the TT and [4M0 906 961 EL](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-4M0906961EL) for the R8. It gives no separate row for the TT RS. I left its part number open. All three records have `version: null` because the bulletin gives no installed or target MMI version. You can find them by model or bulletin number.

### Do the R8 and TT share a cluster version?

The same map symptom led to different software targets. On some US cars a piece of the map appeared inside the speedometer with the large dials selected. [Audi’s illustration and vehicle ranges](https://static.nhtsa.gov/odi/tsbs/2018/MC-10153134-9999.pdf#page=1) show the limits of this example. The [J285 table on page 2](https://static.nhtsa.gov/odi/tsbs/2018/MC-10153134-9999.pdf#page=2) gives these minimum versions for that specific issue.

| Model year 2017 | Cluster software part number in the old column | Bulletin target |
|---|---|---|
| R8 | `4S0 920 890 A` | [J285 0253](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-J285-0253) or higher |
| TT | `8S0 920 790 B` | [J285 0296](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-J285-0296) or higher |

The R8 row changes from `890 A` in the old column to `790 A` in the new one. The TT row repeats `790 B`. A [separate Audi table for a different issue](https://static.nhtsa.gov/odi/tsbs/2019/MC-10163123-0001.pdf#page=2) lists both R8 numbers under 0253 and two TT numbers ending in B under 0296. Neither table covers a TT number without a suffix. The last letter alone cannot establish compatibility, CarPlay support or the version installed in a particular car.

### Which TT version goes with MU 1339?

The [2019 TT Coupé](https://github.com/wrngwrld/mmi-car-customizer/issues/8) shows `MHI2_ER_AU43x_P5098` with MU 1339. A [2020 TT RS](https://github.com/zakklmv/wireless-carplay-altscreen-dongles/issues/4) shows `MHI2_ER_AU43x_P5151` with the same MU reading. [Compare the two trains](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MU1339). In the TT RS report, the wireless adapter has its own version. Only the MMI fields belong in the index.

| What the driver saw | How to look it up |
|---|---|
| A [2015 TTS](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/issues/53) with `MHI2_ER_AUG24_S1068` and MU `0364` | [S1068 / MU 0364](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-S1068/MU0364) keeps the S and the leading zero. |
| A [TT RS in Taiwan](https://github.com/Tristar10/audi-tt-8s-altscreen/issues/2) with `MHI2_TW_AU43x_P1601` and MU `1601` | [P1601 / MU 1601](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-P1601/MU1601) records both fields. The US version mentioned in the question was a comparison. |

One other TT owner gave P5098 and MU 1339 [in one report](https://github.com/Tristar10/audi-tt-8s-altscreen/issues/1) and [again in another](https://github.com/mib2h/mib2h-cluster-map/issues/99). The dates disagree, so I counted the car once and left its year blank. All ten TT, TT RS and TTS version records describe installed versions only. I have no factory navigation test for these cars.

The [2019 TT owner’s emulator report](https://github.com/wrngwrld/mmi-car-customizer/issues/8#issuecomment-8275477152) separates startup from display behaviour. The latest run showed the car and passed 19 of 19 menu transitions in that session. Some earlier sessions ended in a QNX shutdown even with the original graphics. The setup changed between runs, so the cold-start success rate is unknown. I keep this separate from [my A3 cold starts](results.md#ten-cold-starts-with-the-centre-screen).

### Does every Q3 F3 use the same MMI?

No. In the [Q3 F3 reports](https://al0x99.github.io/audi-mmi-cockpit/models/#model=Q3+F3), five 2019–2021 cars (including a [2019 car](https://github.com/CrEaK/mh2p-cluster/issues/13) and a [2020 car](https://github.com/CrEaK/mh2p-cluster/issues/72)) have MH2p trains. [Another Q3 F3 driver](https://forums.ross-tech.com/index.php?threads/38216/#post-343844) read `MHI3_ER_AU_P3454`. The post leaves the model year open.

That [same train](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MHI3_ER_AU_P3454) appears in a [2021 A3 8Y question](https://github.com/aslaniar/mib3-carplay-cluster/issues/7). Neither driver confirmed a phone map between the dials. The [Q3 FJ readings](https://al0x99.github.io/audi-mmi-cockpit/models/#model=Q3+FJ) come from myAudi and use dotted numbers.

### MIB2+ on the Q3 and Q7

[Search for 2718](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-2718) and the matches are Q3 records. The general instructions in [Audi of America bulletin 2068233/5, page 4](https://static.nhtsa.gov/odi/tsbs/2025/MC-11020375-0001.pdf#page=4) mention three starting versions together. The [tables for unit 005F on page 2](https://static.nhtsa.gov/odi/tsbs/2025/MC-11020375-0001.pdf#page=2) narrow that down. The Q3 table lists 2711, 2716 and 2718. The A6, A7, A8, e-tron, Q7 and Q8 table lists 2711 and 2716.

[Search for 2873](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-2873) and both groups appear. They share the target version. For equipment code I8T, the [parts table on page 5](https://static.nhtsa.gov/odi/tsbs/2025/MC-11020375-0001.pdf#page=5) lists [4K0 906 961 Q](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-4K0906961Q) for the Q3 and [4K0 906 961 AC](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-4K0906961AC) for a group that includes the Q7. The Q7 with I8V appears under [4K0 906 961 T](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-4K0906961T). I used the [model names and years in revision 2](https://static.nhtsa.gov/odi/tsbs/2023/MC-10232046-0001.pdf#page=1) to read the sales types in revision 5. The index covers the models named in the later media table.

[Audi lists missing cluster directions](https://static.nhtsa.gov/odi/tsbs/2025/MC-11020375-0001.pdf#page=3) among the symptoms. The bulletin does not identify a phone app. A [separate Audi reference for wireless CarPlay](https://static.nhtsa.gov/odi/tsbs/2024/MC-10254054-0001.pdf#page=3) includes the US 2020 Q3 and Q7 with MIB2+ and ConBox Low. It describes the connection to the MMI. It leaves open what the driver saw between the dials.

### Which MH2p train ends in P2711 or P2873?

I found five full trains for each suffix in owner reports. Compare the [P2711 reports](https://al0x99.github.io/audi-mmi-cockpit/models/#evidence=version&version=2711) or [P2873 reports](https://al0x99.github.io/audi-mmi-cockpit/models/#evidence=version&version=2873) separately from the US bulletin. The reports come from third-party display projects. I recorded the identifiers only. They cannot establish how the original display behaves.

| Train prefix | P2711 | P2873 |
|---|---|---|
| `MH2p_ER_AU` | [A1 and Q3](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MH2P_ER_AU_P2711) | [Q3](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MH2P_ER_AU_P2873) |
| `MH2p_US_AU` | — | [Q3](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MH2P_US_AU_P2873) |
| `MH2p_ER_AUG33` | [A6](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MH2P_ER_AUG33_P2711) | — |
| `MH2p_ER_AUG35` | [A6, A7, Q7, Q8, SQ7 and e-tron](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MH2P_ER_AUG35_P2711) | [A6, S6, RS6, S7, A8, Q8 and e-tron](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MH2P_ER_AUG35_P2873) |
| `MH2p_AS_AUG35` | [A6, A6L, A7 and e-tron](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MH2P_AS_AUG35_P2711) | [A6L, A7 and A8](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MH2P_AS_AUG35_P2873) |
| `MH2p_US_AUG35` | [e-tron](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MH2P_US_AUG35_P2711) | [Q7 and e-tron](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MH2P_US_AUG35_P2873) |

For example, the [UK e-tron 55](https://github.com/CrEaK/mh2p-cluster/issues/3) and [US e-tron](https://github.com/CrEaK/mh2p-cluster/issues/54) both end in `P2711`. Copy the whole line to distinguish `ER` from `US`. Each link in the table matches either spelling of `MH2p` or `MH2P`. I left the MU number open for each of these readings.

The [six A6 C8 reports on P2711](https://al0x99.github.io/audi-mmi-cockpit/models/#model=A6&version=P2711&evidence=version) also differ across `ER_AUG35`, `ER_AUG33`, `AS_AUG35` and US readings. A 2020 Avant shows `ER_AUG35`, while a 2019 A6 in China shows `AS_AUG35`. Both owners used third-party display software, so I recorded the train numbers only.

The [two Q8 owners](https://al0x99.github.io/audi-mmi-cockpit/models/#model=Q8&evidence=version) reported `P2873` on a 2019 car and `P2711` on a 2020 car. Both quoted `ER` trains. In [Audi’s US bulletin](https://static.nhtsa.gov/odi/tsbs/2025/MC-11020375-0001.pdf#page=4), `2873` is an update target.

### Should I keep the final digit in `K2716_1`?

Yes. A [2020 SQ7 owner](https://github.com/CrEaK/mh2p-cluster/issues/63) listed `MH2p_ER_AUG35_K2716_1`. A reader in the [e-tron discussion](https://www.motor-talk.de/forum/e-tron-ge-firmwareuebersicht-t7346301.html?page=2#post64549028) asked how to compare that same line with `P2873`. I could confirm the train in both posts. Only the SQ7 post names the car alongside the reading.

Search [K2716_1](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-K2716_1) for the exact code or [2716](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-2716) to include US bulletins that mention those digits. The final `_1` belongs to the train. Leave the MU field blank unless the unit shows a separate MU number.

## Phone maps, turns and the head-up display

### Does it work over USB?

If the route appears on the centre screen, compare the [wired](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=wired) and [wireless](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=wireless) reports. One [A4 driver on 4398](https://www.motor-talk.de/forum/googlemaps-auf-audi-virtual-cockpit-plus-t8391241.html#post72992589) saw turns on both displays over USB. [Another A4 driver on 4398](https://www.motor-talk.de/forum/googlemaps-auf-audi-virtual-cockpit-plus-t8391241.html?page=1#post73708144) reported missing arrows over USB. The [follow-up](https://www.motor-talk.de/forum/googlemaps-auf-audi-virtual-cockpit-plus-t8391241.html?page=1#post73723549) says Maps 25.x restored them, leaving the connection for that test open.

If the phone **only connects over USB**, two US bulletins help distinguish equipment from a pairing fault.

* **Wireless CarPlay support.** On [page 3 of 2062466/5](https://static.nhtsa.gov/odi/tsbs/2024/MC-10254054-0001.pdf#page=3), Audi excludes model year 2020 A4 and A5 with MIB3 and lists both from 2021. The [Q3 entries](https://al0x99.github.io/audi-mmi-cockpit/models/#model=Q3&version=2062466%2F5) show a different change. Audi lists wireless CarPlay with MIB2+ through 2021 and with MIB3 from 2022.
* **Grey phone tiles.** [2073333/5, pages 1–2](https://static.nhtsa.gov/odi/tsbs/2024/MC-11002914-0001.pdf) describes cars where the 5 GHz network can be unavailable. CarPlay or Android Auto works over USB while wireless pairing fails. Audi identifies the communication unit as J949 (0075). [Check the models and years](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-2073333/5) before comparing. The Q7 group starts in 2023, so the [2022 Q7 with missing turns](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=Q7+wireless) falls outside this bulletin.

Neither bulletin gives an MMI version that would restore turn arrows. I keep the connection (`wired` or `wireless`) on the specific phone setup in the report. A search for `wireless 26.02` can find the Q7. Searching for `wireless 25.x` leaves it out because the owner did not say how the phone connected for that test.

### Was the turn missing or pointing the wrong way?

Compare the cluster and the head-up display (HUD) for **the same turn**. Note whether the windscreen showed an arrow, just a street name, or no navigation at all. If you saw two different arrows, record both directions.

**Did only the large arrow disappear?** A [US driver in a Q6 discussion](https://www.reddit.com/r/AudiQ6/comments/1hoy5di/comment/m4ifv0f/) still saw the next turn and distance in the HUD. The large augmented reality (AR) arrow seen with the built-in navigation was missing. [Another Q6 discussion](https://www.reddit.com/r/AudiQ6/comments/1k8iy6v/comment/mp85wod/) describes turn instructions without the animation in Waze. The writer saw the same with Apple Maps via CarPlay. Neither reply gives an MMI version.

In the [report form](https://github.com/al0x99/audi-mmi-cockpit/issues/new?template=navigation.yml), choose **Turn arrow or symbol** if a small turn arrow remained. If you remember seeing directions but cannot recall a symbol, choose **Guidance shown, unsure about a turn symbol**. Describe the missing animation separately. Choose **HUD fitted, no navigation guidance** only if the display showed no route information.

**Did the result change between starts?** On a [2020 A6 Avant](https://github.com/CrEaK/mh2p-cluster/issues/32) with third-party display software, the cluster kept showing the turn while the HUD sometimes showed only the street name. The driver used Google Maps over wireless CarPlay. The owner [saw no recurrence with betas 7 and 8](https://github.com/CrEaK/mh2p-cluster/issues/32#issuecomment-8282734839). Those are versions of the add-on. The reported MMI train was `MH2p_ER_AUG35_P2711`.

Two US Audi bulletins describe distinct cases on cars with a HUD. Neither identifies a phone app.

| What the driver saw | Model years and families | What Audi documented |
|---|---|---|
| Opposite arrows | [2020 A4, S4, A5, S5 and RS5](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-2061400/1) | [2061400/1, page 1](https://static.nhtsa.gov/odi/tsbs/2020/MC-10183460-0001.pdf#page=1) gives a right turn on the HUD and a left turn on the other screens. The numbers 1912 and 1952 on [page 2](https://static.nhtsa.gov/odi/tsbs/2020/MC-10183460-0001.pdf#page=2) refer to the J898 display controller. I keep them out of MMI version searches. |
| Some instructions missing | [2021–2024 A4, S4, A5, S5, RS5, Q5 and SQ5](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-2071920/1) | [2071920/1, page 1](https://static.nhtsa.gov/odi/tsbs/2023/MC-10244539-0001.pdf#page=1) explains that the HUD cannot show every instruction requested by the J794 infotainment unit. The bulletin leaves the individual manoeuvres unspecified. |

The source of the route matters too. A [2022 Q5 e owner](https://www.reddit.com/r/AudiQ5/comments/1dhcixj/comment/l8xtx8r/) saw HUD directions with Audi navigation and reported no turns there with Android Auto. That report gives no MMI version or app name. I cannot tie it to the bulletin.

A [2026 SQ5 driver](https://www.reddit.com/r/Audi/comments/1ypatgf/did_turn_by_turn_get_removed_from_hud_with_recent/) still saw CarPlay directions on the centre screen after a dealer update but missed the blue HUD arrow. The driver [found a navigation setting under the HUD controls](https://www.reddit.com/r/Audi/comments/1ypatgf/comment/19uesdqqmupes/). The follow-up leaves the next route unconfirmed. This model year falls outside both bulletins.

### Did the Q7 show a map or just the next turn?

In a [Q7 4M discussion](https://www.motor-talk.de/forum/google-maps-im-head-up-display-t8492203.html#post73840840), one driver [initially reported guidance only on the windscreen](https://www.motor-talk.de/forum/google-maps-im-head-up-display-t8492203.html#post73897057). The next day, the driver [confirmed arrows between the dials as well](https://www.motor-talk.de/forum/google-maps-im-head-up-display-t8492203.html#post73907518), with no map there. The setup was [Google Maps over wireless CarPlay on an iPhone 15 Pro with iOS 26.3](https://www.motor-talk.de/forum/google-maps-im-head-up-display-t8492203.html#post73980103).

I count that as one corrected observation. The posts give an April 2021 registration date and no MMI version. A [second participant with a model year 2025 car](https://www.motor-talk.de/forum/google-maps-im-head-up-display-t8492203.html#post73904488) saw arrows and distance on both displays with Google Maps and Apple Maps. Neither report establishes a firmware change.

### Did the cluster switch views or show a phone map?

When you [report a phone map](https://github.com/al0x99/audi-mmi-cockpit/issues/new?template=navigation.yml), describe what stayed between the dials **during guidance**. If the view changed when you started or cancelled the route, include that detail. A map can appear briefly before the first turn.

One 2025 A5 B10 driver followed Google Maps over CarPlay for several weeks. The driver gave no MMI version, so these observations stay outside the version table.

| Date in 2026 | What the driver saw in the cluster |
| --- | --- |
| [26 May](https://www.motor-talk.de/forum/anzeigemoeglichkeiten-mmi-bj-2025-t8575774.html#post74606506) | The map sometimes stayed visible without a route. With guidance active, the blue route appeared for about a second and disappeared. |
| [29 May](https://www.motor-talk.de/forum/anzeigemoeglichkeiten-mmi-bj-2025-t8575774.html#post74636230) | Google Maps guidance appeared after the driver switched to Apple Maps and ended Apple Maps guidance. |
| [3 July](https://www.motor-talk.de/forum/anzeigemoeglichkeiten-mmi-bj-2025-t8575774.html?page=1#post74884732) | The driver reported seeing the Google Maps route. The post does not say whether switching apps was still necessary. |

A [2025 Q5 e-hybrid driver on 03.10.00/C](https://www.reddit.com/r/AudiQ5/comments/1vtdn7g/surprise_google_maps_on_drivers_dash_through/) saw Google Maps in the cluster and directions on the windscreen. The map stayed available after the driver cancelled the route. The driver left the cluster arrows unspecified.

On a [2026 Q5](https://www.reddit.com/r/Audi/comments/1t8snpu/comment/ol10rsk/), starting a Google Maps route in CarPlay or getting a new route switched the cluster to the navigation view. [The same driver clarified](https://www.reddit.com/r/Audi/comments/1t8snpu/comment/ol1ajf9/) that the cluster displayed a message pointing to the MMI screen. The driver gave no software version, so I left that car out of the version table.

The [cluster map filter](https://al0x99.github.io/audi-mmi-cockpit/navigation/#map=phone) records what the driver saw between the dials. A [full-screen Waze map without turn instructions](https://al0x99.github.io/audi-mmi-cockpit/navigation/#cluster=none&map=phone) and [turn arrows without a map](https://al0x99.github.io/audi-mmi-cockpit/navigation/#cluster=shown&map=none) are separate results. Select [Audi map](https://al0x99.github.io/audi-mmi-cockpit/navigation/#map=audi) for reports where the car kept its own map during phone navigation.

### What if I can see directions but no phone map?

[No phone map](https://al0x99.github.io/audi-mmi-cockpit/navigation/#map=no-phone) includes three kinds of report. The driver saw Audi’s own map (`audi`), saw no map at all (`none`), or ruled out the phone map without describing the background (`no-phone`). Each value describes one view during guidance. I leave `clusterMap` out if the driver reported only turns or did not say what happened during a route.

On [4398](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=4398&map=no-phone), an [RS4 driver](https://www.audi-sport.net/xf/threads/447358/page-3#post-3868566) saw Apple Maps arrows and lane guidance without the Apple map. The report leaves the background unspecified. An [A3 driver](https://www.reddit.com/r/Audi/comments/1u9ce2f/comment/osf82x4/) and an [RS3 driver](https://www.motor-talk.de/forum/aktuellste-mmi-version-t7409425.html?page=20#post73361299) explicitly reported [no map at all](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=4398&map=none).

A [2024 Q5 Premium Plus owner](https://www.reddit.com/r/AudiQ5/comments/1cf97i2/apple_map_shown_in_2024_q5_virtual_cockpit/) saw no Apple Maps view in a car without the navigation package. The post does not confirm the phone version or whether a route was active. I indexed [4014 on the Q5](https://al0x99.github.io/audi-mmi-cockpit/models/#model=Q5&year=2024&version=4014) and left the map result open.

### Do turn arrows require MMI 4420?

An [A6 discussion](https://github.com/aslaniar/mib3-carplay-cluster/issues/12#issuecomment-8280452561) raised 4420 as a possible starting point. [The contributor clarified](https://github.com/aslaniar/mib3-carplay-cluster/issues/12#issuecomment-8280932642) that the 4420 package was for a Chinese-market B9.5. That leaves the original question about the A6 C8 open. Drivers have also reported arrows on 4397.

| What the driver reported | What reached the cluster |
|---|---|
| [A6 C8, 3617](https://github.com/aslaniar/mib3-carplay-cluster/issues/12#issuecomment-8256584343) | Audi's map stayed visible. The driver saw Android Auto guidance on the centre screen and neither the route nor arrows in the cluster. |
| [A6L, 4026](https://github.com/aslaniar/mib3-carplay-cluster/issues/12#issuecomment-8281549321) | With an iPhone connected directly to the MMI, the contributor reported [CarPlay arrows without a full phone map](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=A6L+4026&cluster=shown&map=no-phone). The reply leaves the app, wired or wireless connection and HUD open. |
| [A6, 4397](https://www.motor-talk.de/forum/fl-mmi-softwarestand-t6932577.html?page=14#post72886727) | The driver [saw turn symbols in the Virtual Cockpit and HUD](https://www.motor-talk.de/forum/fl-mmi-softwarestand-t6932577.html?page=14#post72856809) with Apple Maps on CarPlay and Google Maps on Android Auto. |
| [2022 e-tron GT](https://www.motor-talk.de/forum/uebersicht-software-updates-etron-gt-rs-t7178759.html?page=9#post72937749), 3853 to 4397 | The driver [saw Google Maps arrows on both displays](https://www.motor-talk.de/forum/uebersicht-software-updates-etron-gt-rs-t7178759.html?page=9#post72934953). The post groups CarPlay and Android Auto together, so I counted one observation. |

[Compare the 4397 reports](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=4397). None of these observations establishes a minimum version for another car or confirms a full phone map between the dials.

### Why ask about the dials on an A6?

[Two A6 drivers on 4397](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=A6+4397) used Google Maps over Android Auto and Apple Maps over CarPlay. One [reported turn symbols in the Virtual Cockpit and on the windscreen](https://www.motor-talk.de/forum/fl-mmi-softwarestand-t6932577.html?page=14#post72856809) with both combinations and [confirmed the A6 version](https://www.motor-talk.de/forum/fl-mmi-softwarestand-t6932577.html?page=14#post72886727) in a follow-up.

The [other A6 C8](https://www.motor-talk.de/forum/carplay-im-hud-t8336331.html?page=1) was a 2022 model with analogue dials. [With Android Auto](https://www.motor-talk.de/forum/apple-carplay-navigationsanzeige-im-hud-t7540632.html?page=1#post73485749), the small screen between the dials showed lane arrows and the head-up display showed route text. The next-turn symbol and distance were missing. Audi's built-in navigation did show turn arrows on the windscreen. [With CarPlay](https://www.motor-talk.de/forum/apple-carplay-navigationsanzeige-im-hud-t7540632.html?page=2), the driver again saw no turn symbol on the windscreen with either Apple Maps or Google Maps. The driver left the cluster result open for those two tests.

### Can the cluster show lanes without the next turn?

Yes. The [A6 with analogue dials](https://al0x99.github.io/audi-mmi-cockpit/navigation/#cluster=none&lanes=shown) is one example. A row of arrows showed which lane to take, but the display omitted the next turn and distance. The [RS3 driver](https://www.audizine.com/threads/google-navigation-in-hud.1011073/#post-15234252) saw turns with three apps. [Filter for lanes on that RS3](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=RS3+4853&lanes=shown) and only the Google Maps line matches.

I record lane guidance between the dials as `clusterLanes` for each app and version. [Lanes shown](https://al0x99.github.io/audi-mmi-cockpit/navigation/#lanes=shown) and [none shown](https://al0x99.github.io/audi-mmi-cockpit/navigation/#lanes=none) both exclude unknown results. This concerns navigation at a junction. It says nothing about steering assistance.

On a [2019 A6 in China](https://github.com/CrEaK/mh2p-cluster/issues/79) the driver [compared lane guidance across apps](https://github.com/CrEaK/mh2p-cluster/issues/79#issuecomment-8281289955) using third-party display software. I included the [MMI version](https://al0x99.github.io/audi-mmi-cockpit/models/#a6-cn-mh2p-p2711) only.

### Did an e-tron on 4397 show CarPlay arrows on the windscreen?

Yes, on [one e-tron GE](https://www.motor-talk.de/forum/e-tron-ge-firmwareuebersicht-t7346301.html?page=6#post73240649). The driver saw the arrows in both the Virtual Cockpit and the head-up display, then [checked the version again the next day](https://www.motor-talk.de/forum/e-tron-ge-firmwareuebersicht-t7346301.html?page=6#post73246025) and corrected it to 4397. The post gives neither the full software train nor the navigation app.

The [two e-tron S posts](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-MPR3_ER_AU_P4397) identify the same train, `MPR3_ER_AU_P4397`. One of them reports CarPlay guidance on the windscreen, without describing the symbol.

| Car | What the owner reported |
| --- | --- |
| [e-tron S](https://github.com/slzn/ScreenOnAuto-releases/issues/136#issuecomment-7998836895) | MMI build `38.24-241618`. In an Android Auto discussion the owner described turns and distances in the cluster without the Google Maps view. No HUD result. |
| [2022 e-tron S Sportback](https://github.com/Squallman/mpr3-carplay-vc/issues/6#issuecomment-8286902017) | Cluster software `0115` and HUD software `6051`. CarPlay navigation instructions appeared in the Virtual Cockpit and on the HUD. No app named and no full map in the cluster. |

[Compare the 4397 reports](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=4397). If you have another reading from an e-tron S, the [navigation form](https://github.com/al0x99/audi-mmi-cockpit/issues/new?template=navigation.yml) lets you record what the cluster and windscreen showed for the same turn. Include the app name and any text that appeared without an arrow.

### Reading a phone report

The [navigation table](https://al0x99.github.io/audi-mmi-cockpit/navigation/#reports) has **56 rows**. It counts 51 owner reports, four open questions and one A3 bench result. Of the 51 owner reports, 50 describe 73 setups across 22 model names. The remaining [RS3 report on 4430](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=RS3+4430) has a written observation only. A driver trying three apps can contribute three setups in one row.

Each setup in `navigation` describes one combination of phone, app and observed displays. I leave a field out when the driver did not specify it.

| In one setup | What the field records |
|---|---|
| `version` and `appVersion` | iOS or Android Auto version and the separate navigation app version. The MMI identifier belongs to the car record. |
| `clusterArrows` or `clusterGuidance` | Whether the driver saw a turn arrow, or a more general statement about directions when the symbol was unclear |
| `hudGuidance` or `hudView` | A general HUD result or a specific view (`street`, `arrows`, `symbol` or `no-arrow`) |

[Turn symbol shown](https://al0x99.github.io/audi-mmi-cockpit/navigation/#hud=symbol) finds drivers who described an arrow or another turn pictogram on the windscreen. I use `arrows` when the driver names an arrow and `symbol` when the shape is unclear. [Guidance shown](https://al0x99.github.io/audi-mmi-cockpit/navigation/#hud=shown) also includes less specific reports. On the [RS3 with 4853](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=RS3+4853&hud=symbol), the driver saw turn arrows with three apps. Only Google Maps also showed lane guidance.

[No turn symbol](https://al0x99.github.io/audi-mmi-cockpit/navigation/#hud=no-arrow) covers reports where the driver explicitly missed the symbol and saw other route text or left the rest of the display unspecified. I keep **Street name only** and **No guidance** separate when the driver gives either of those precise descriptions.

The [navigation guide](https://al0x99.github.io/audi-mmi-cockpit/navigation/#reports) checks the app, version and both displays within one setup. For example, a [Q4 showed turns in the cluster with no HUD guidance](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=Q4&cluster=shown&hud=none). An [SQ6 kept directions only on the head-up display](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=SQ6&cluster=none&hud=shown) with Maps 26.x. A blue line marks the matching setups when others differ. Choose **All reports** to include cars with no result for a display.

To share a comparison, select the displays and use a model code, four-digit version or app name from the table. Copy the address when it shows the filters after `#`. Other search text stays out of the address.

**No HUD fitted** finds cars where the owner explicitly said the display was absent. In the data, `hudFitted` describes the car. When it is false, every app must leave both `hudGuidance` and `hudView` unset. **No guidance** finds an app that gave no directions on an installed display. A [2023 e-tron GT driver on 4430](https://www.reddit.com/r/etron/comments/1pfvg50/comment/nsrnepc/) saw guidance there with Apple Maps and Google Maps. Only Waze belongs under **No guidance** for that car.

**Street name only** covers the [first Apple Maps result on an S6 C8](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=S6&cluster=shown&hud=street). The driver saw a turn arrow and distance between the dials. [After a January 2026 update](https://www.motor-talk.de/forum/apple-carplay-navigationsanzeige-im-hud-t7540632.html?page=2#post73588185), the head-up display also showed arrows. I left the later cluster result open. An [RS6 driver](https://www.motor-talk.de/forum/apple-carplay-navigationsanzeige-im-hud-t7540632.html) saw no HUD directions with either Google Maps or Apple Maps.

Both drivers left the MMI version open. In the [model index](https://al0x99.github.io/audi-mmi-cockpit/models/#evidence=owner), select **Owner report** and type `unknown` to find seven reports with a model year and no MMI version. The Q7 (2022), e-tron 55 and SQ6 e-tron have app version details. The Q6 e-tron, Q7 (2025), S6 and RS6 compare HUD results. These observations leave the cause of the display change open.

On a [2024 S5](https://www.reddit.com/r/Audi/comments/1u6lwa0/comment/orw1yvc/), the owner saw Apple Maps directions in the cluster. The version screen listed `4805`, the package `MHI3_US_AU_P4805` and a separate MMI software version, `3B.24-241618`. I keep that last value in `mmiBuild`. Any of the three finds the [S5 report](https://al0x99.github.io/audi-mmi-cockpit/models/#s5-p4805). A [2023 RS5](https://al0x99.github.io/audi-mmi-cockpit/models/#rs5-p4430) has its own report on P4430.

On a [2025 A3 with 4853](https://www.motor-talk.de/forum/google-navi-ueber-android-auto-t7914468.html?page=2#post73757752), Audi navigation still gave instructions when Android Auto and Google Maps did not. In February 2026 the [same driver compared Maps 26.x and 25.x](https://www.motor-talk.de/forum/google-navi-ueber-android-auto-t7914468.html?page=2#post73790008). The cluster showed directions again with 25.x. The [March follow-up](https://www.motor-talk.de/forum/google-navi-ueber-android-auto-t7914468.html?page=2#post74020474) confirms 4853 and leaves the exact working app build open.

A [second A3 driver on 4572](https://www.motor-talk.de/forum/google-navi-ueber-android-auto-t7914468.html?page=2#post74050567) reported [no directions in the cluster](https://www.motor-talk.de/forum/google-navi-ueber-android-auto-t7914468.html?page=2#post74050756). The driver supplied the MMI build `3D.28-251200`, [partial phone versions](https://www.motor-talk.de/forum/google-navi-ueber-android-auto-t7914468.html?page=2#post74020378) and [the status of Audi navigation](https://www.motor-talk.de/forum/google-navi-ueber-android-auto-t7914468.html?page=2#post74050792). I kept the original `xxxx` in the app versions so a search cannot imply an exact match.

On the same MMI number, [one CarPlay driver](https://www.audi-sport.net/xf/threads/446760/page-2#post-3868527) saw a prompt to check the MMI. [Another driver](https://www.audi-sport.net/xf/threads/446760/page-2#post-3871199) saw directions on both displays, then lost them after missing a turn. The second driver [described turns without a map](https://www.audi-sport.net/xf/threads/446760/page-2#post-3871420). The posts leave the cause open.

The [2022 Q7](https://support.google.com/androidauto/thread/403111834?hl=en&msgid=411593190) and [2025 SQ6 e-tron](https://support.google.com/androidauto/thread/403111834?hl=en&msgid=411546344) drivers both lost cluster guidance. The SQ6 kept basic directions in the head-up display. The Q7 lost those as well. Neither driver gave the MMI version. I use `"version": null` at the top level for reports with a model year and a named app version. Search for `unknown` in the [model index](https://al0x99.github.io/audi-mmi-cockpit/models/#q7-2022-maps) to see these cases.

The Q7 driver first named Google Maps 26.02.16.851972749. In a [follow-up on 26.15.01.894202351](https://support.google.com/androidauto/thread/403111834?hl=en&msgid=426029942), the same driver said navigation worked again without identifying the display. On 12 June 2026 the [Android Auto team](https://support.google.com/androidauto/thread/403111834?hl=en&msgid=441037908) reported a fix in Maps 26.23 for missing turn guidance. Neither driver confirmed the result on 26.23.

An [RS4 driver with 4398](https://www.audi-sport.net/xf/threads/447358/page-3#post-3868566) reported Apple Maps arrows and lane guidance via CarPlay. The driver speculated about Android Auto, so the [RS4 entry](https://al0x99.github.io/audi-mmi-cockpit/models/#rs4-4398) only records CarPlay. In a [later post](https://www.audi-sport.net/xf/threads/446760/page-2#post-3871732), the same driver described guidance freezing or disappearing while charging via the armrest USB port. The post does not restate the MMI version or establish a cause.

### Did Google Maps stop showing directions on the Q6 windscreen?

A [2025 Q6 e-tron owner](https://www.reddit.com/r/etron/comments/1tda69u/google_maps_navigation_via_apple_car_play_no/) saw directions from Google Maps over CarPlay on the head-up display. Later, the directions disappeared. The owner also mentioned two recent updates, one to the car and one to iOS. The report gives neither version and leaves the view between the dials open. The timing alone cannot identify a cause.

Try the [earlier reading](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=Q6+Earlier&hud=shown) and the [later one](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=Q6+Later&hud=none). Both links lead to the same car. Each highlights the matching line, so the two results count as one owner report.

I mark a pair with `followUp: true` only when the driver describes the same app at two points in time. I put the earlier observation first, even if the driver later went back to an older app version. On the [A4 with 4398](https://al0x99.github.io/audi-mmi-cockpit/navigation/#q=A4+4398+Later&cluster=shown), the driver saw arrows again with Maps 25.x. Only the earlier 26.x report mentions a cable.

## Navigation settings

| Setting | MHI3_ER_AU_P3853 | MHI3_ER_AU_P4398 |
|---|---|---|
| CarPlay route guidance | Unspecified | Enabled |
| Manoeuvre storage for the cluster | Unspecified | 1 |
| Manoeuvre storage for the head-up display | Unspecified | 8 |
| CarPlay alternate screen | Unspecified | Disabled |
| Android Auto navigation status service | Disabled | Enabled |
| CarPlay video destination | Centre display, surface 93 | Centre display, surface 93 |
| Android Auto video surface | 93 | 93 |

“Unspecified” means the field is absent. The display capacities describe how many manoeuvres can be stored. Only an observation on the car can establish what the driver sees.

Binary inspection of the two packages separates turn guidance from a second CarPlay map stream:

- **Turn guidance in P4398:** `dio_manager` (CarPlay iAP2 `0x5200`–`0x5204`) and `gal` (Android Auto structured navigation metadata) forward manoeuvres to `/usr/bin/tbt_renderer` on the system partition. `tbt_renderer` requests a single CarPlay stream (`DISPLAY_COMPONENT_IC`, `id=1`) and renders both the cluster (`Displayable_Native_TurnByTurn`, `34`, `1024×322` → `Cluster_Display_Subframe`) and HUD (`Displayable_Native_TurnByTurn_HUD`, `36`, `480×240` → `Virtual_Display_HUD_ETH`/`MOST`) from one scene (`tbt_navigation.iaa`) on `Layer_Map_Route_Guidance_Native`, without touching displayable `49` or `/headupdisplay`, while publishing `/guidancefocus/naviCompacts`. In P4398 `BrowserFpk` draws no HTML/SVG arrows itself: `KdkService` activates `Layer_Map_Route_Guidance` (`858×320`) and requests the KDK flap whenever a non-MIB navigation source sets `maneuverDetailView.active`. Neither `dio_manager` nor `gal` contains this path in P3853.
- **Alternate CarPlay screen (`altScreen`) and video routing:** `libairplay.so` moves from `AirPlay/320.17.7` in P3853 (which rejects stream type `111`) to `AirPlay/450.14.2` in P4398 (which accepts stream type `111` at the session layer, including ChaCha20-Poly1305/AES-CTR encryption and native handling of opcodes `2`–`5`, including `KeepAliveWithBody`). However, in P4398 `dio_manager` leaves `addAltDisplay` and `addAlternateViewAreas` unreachable (zero callers), does not import `AirPlayReceiverSessionShowUI`, `StopUI` or `CopyAltScreenURLs`, and has no hidden JSON keys beyond `enabledFeatures.altScreen`. Inside `libairplay.so`, `ScreenStreamStart` ignores `AirPlayStreamType` and binds every decoder instance to the single `Displayable_External_Smarthphone` surface (`93`). On the graphics side, `mcp_displaymanager` composites `Cluster_Display` (`1`) and `Cluster_Display_Subframe` (`80`) directly onto the LVDS `WHITE_CONNECTOR` (`1920×722`) via DRM/KMS (with no per-layer displayable whitelist, whereas `videoencoderservice` serves only virtual MOST/Ethernet displays `90`–`95`), while `layerconfig.json` defines no media or smartphone video layer on `Cluster_Display` or `Cluster_Display_Subframe`. Changing `altScreen` in `dio_manager.json` alone therefore cannot produce a second CarPlay video stream to the cluster on `MHI3_ER_AU_P4398`.

I used the [local comparison command](#compare-two-packages) on the two smartphone settings files from each release. It found five differences. Both video surfaces stayed at 93.

For example, [an A3 owner with software 4398](https://www.reddit.com/r/Audi/comments/1u9ce2f/comment/osf82x4/) saw arrows and distances in the cluster and head-up display. The owner did not report a separate phone map. [A Q5 FY test](https://mqb.pl/en/android-auto-carplay-arrows-hud-virtual-cockpit-mib3/) names the full P4398 train and also describes turn guidance. The A3 report gives only the number.

### Does 93 send the phone map to the head-up display?

The number appears in **two separate tables** in both packages. A display ID names an output. A displayable ID names a surface that software can draw into. Check which field supplied the number before following it.

| C3, index 9 | P3853 | P4398 |
|---|---|---|
| Phone video surface in `displaymanager.json` | 93 | 93 |
| Ethernet HUD display ID in the same file | 93 | 93 |
| CarPlay display and layer in `dio_manager.json` | `Driver_Display`, `Layer_Media_Base` | Same |
| ID of `Driver_Display` | 0 | 0 |
| Native cluster map guidance surface | Unspecified | 49 |

Both phone integrations name surface 93. The CarPlay file separately names the centre display. Matching 93 to the HUD by number alone would put the video on the wrong screen.

I checked group `0` in `layerconfig.json` as well. On P4398, `Layer_Map_Route_Guidance_Native` appears in the cluster subframe and in both virtual HUD outputs (MOST and Ethernet). All three lists are present on P3853 without that layer. The ordinary guidance layer remains in all three. The native layer name does not tell me which app supplied a manoeuvre or whether the driver saw a phone map.

## What I checked

| Package | Media part number | Manifest version field (`PackageVersion`) | Application images checked |
|---|---|---|---|
| `MHI3_ER_AU_P3853` | [8W0 906 961 BA](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-8W0906961BA) | [1.0.11920](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-1.0.11920) | C1 (5), C3 (9, 11, 12) |
| `MHI3_ER_AU_P4398` | [8W0 906 961 DG](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-8W0906961DG) | [1.0.17208](https://al0x99.github.io/audi-mmi-cockpit/models/#compare-1.0.17208) | C3 (9, 11, 12), C6 (13), C7 (14) |

The numbers in parentheses are package indexes. Several can contain identical data. Within each release, all copies of the two navigation configuration files had the same SHA-256 digests. Both files changed between releases.

I read `dio_manager.json` and `gal.json` from the regular smartphone integration settings in each image. I left out the separate test configurations. On C3 index 9, I checked the display assignments against `displaymanager.json` and `layerconfig.json`. Both versions distinguish the phone video surface from the cluster map and guidance surfaces.

### Which components changed in 4398?

[An A3 owner asked for a 4398 change list](https://www.motor-talk.de/forum/aktuellste-mmi-version-t7409425.html?page=16#post72546429). I compared five entries in the `Includes` lists of the two European packages above. These labels describe the packages. They cannot establish which bugs Audi fixed or which features a car will display.

| Component in `main.mnf` | P3853 | P4398 |
|---|---|---|
| `MMX3` | 35990022.18000011.0 | 42990025.9040111.0 |
| `SpeechApp` | 305.2051.0 | 311.2437.0 |
| `SpeechResources-EUROW-AU` | 305.2051.0 | 311.2407.0 |
| `SpeechResources-NAR-AU` | 305.2051.0 | 311.2407.0 |
| `HmiRes` | 1.0.0 | 1.0.0 |

**The same label can cover different files.** I matched regular files in the two `hmi_ui_res.img` images by relative path, then compared their SHA-256 digests. Of 6,941 shared paths, 6,663 matched byte for byte and 278 changed. One changed file even kept the same size.

| Directory | Same contents | Changed contents | Only in P3853 | Only in P4398 |
|---|---:|---:|---:|---:|
| `icons` | 5,791 | 12 | 5 | 641 |
| `decorators` | 773 | 156 | 14 | 325 |
| `esel` | 99 | 25 | 0 | 25 |
| `i18n` | 0 | 85 | 0 | 0 |
| **Total** | **6,663** | **278** | **19** | **991** |

The image totals are 6,960 files on P3853 and 7,932 on P4398. A rename counts once on each side. [Compare your own manifest entries](#compare-two-packages) or see [which navigation settings changed](#navigation-settings).

### Running the services

I ran two tests per release using C3 index 9. In each test I started a subset of the original system and infotainment services in two isolated ARM64 guests. The system broker listened and the infotainment service manager ran in all four tests. All 13 file hashes checked inside each guest matched the inputs.

None of the four runs reached the normal system startup signal. The phone integration processes did not start in this test.

### The P4398 player on an A3 cluster

I saw USB track titles, elapsed time and a moving progress bar between the dials of an emulated A3 8Y cluster. The **interface came from P4398**. The MMI services still ran P3853 and the J285 ran SW0088. I used a virtual USB drive. No phone or car was connected.

I first ran eight short sessions, four with each interface. I checked the files the browser loaded against the original C3 application and resource images. With both interfaces I saw the MMI acknowledge Audio without a matching response from the cluster. I checked the [cluster image](results.md#cluster-and-centre-screen-together) separately from the command response.

In the last four sessions I collected extra samples whenever both sides reported Audio. Two sessions let me verify changing titles and times on the cluster.

| Interface and duration | Player changes matched / checked | Why the full video check stayed open |
|---|---|---|
| P4398, 254 s | 34 / 40 | Some decoded frames had no matching return from the renderer |
| P3853, 254 s | Inconclusive | The cluster stayed on the trip computer |
| P3853, 247 s | Inconclusive | A duplicate renderer record made the trace ambiguous |
| P4398, 247 s | 118 / 121 | Two source frames could explain one display update |

These counts cover selected changes in the 539 × 384 player area. I matched the source by timing, then compared the rendered pixels against a bilinear prediction with a tolerance of one level per RGB channel. Swapping the two titles in each check produced a mismatch. The test excludes the heading, sound and the rest of the video stream. The session timings differed, so I cannot rank the releases by reliability.

To use your own 1920 × 720 PNGs, replace `first.png` and `second.png` below with the two paths. [Check the counter on synthetic frames first](results.md#try-the-frame-counter-check).

In the 247-second P4398 run, 3,517 of 23,870 title pixels changed between *Space Echo* and *Urban*. Ignoring one level of rounding left 3,451. This counter compares two displayed images. It cannot identify their source.

```sh
uv run --with pillow tools/count_changes.py --box 725 240 1110 302 first.png second.png
uv run --with pillow tools/count_changes.py --box 725 240 1110 302 --tolerance 1 first.png second.png
```

I also [matched the title and timer across two P4398 recordings](results.md#how-can-i-compare-recordings-that-start-at-different-times) to compare the progress bar at the same displayed second.

A full P4398 session on the bench remains open. For `MHI3_ER_AU_P4398` specifically, static inspection of `dio_manager` and `libairplay.so` rules out a stock second CarPlay video stream via configuration alone; other trains and platforms remain open.

### Does the track title match the timer?

Across the full duration of [three longer recordings](results.md#thirty-minutes-of-full-video), I matched **6,049 of 6,069** player changes. I could read the title, elapsed time and remaining time in 6,048 of those changes. One image was too dim. I compared elapsed plus remaining time with the whole seconds in each of ten USB tracks.

At 44 track changes the timer had already reset for the next track while the old title was still on screen. For example, *Classic Phone* lasts about five seconds. One frame showed it with 0:00 elapsed and 0:15 remaining, then *Passion* appeared. The incoming image already contained that combination. I also saw the two times add up to one extra second once during *Voice*. This check can miss a change between tracks with the same whole-second duration.

I used [two match boxes](results.md#how-can-i-compare-recordings-that-start-at-different-times) on smaller sets of verified PNGs. The 78 P3853 captures shared 70 title and timer combinations with the 76 captures from the first P4398 run. Repeating the comparison with 73 captures from the second P4398 run gave 69 shared combinations. For every shared combination, the whole 1920 × 720 image matched. Other moments can still differ.

### Why does the USB timer start at 0:10?

In five returns from simulated FM to USB, the service reported *Passion* playing at 0 and then 3 seconds. The cluster showed a track list with *Passion* selected. The first readable timer in each case showed **0:10 elapsed and 0:05 remaining**.

I checked every cluster presentation from the accepted USB command through that timer, 177 in all. The list stayed unchanged for **8.10 to 9.77 seconds**, measured from its first presentation to the first different image. The time before the timer appeared includes that list view. I did not measure when sound began.

### Two FM list frames

I count an image only when I can link it to the cluster output. In a separate test, the cluster was already showing the same pixels [1.52 seconds before the upload](results.md#did-the-cluster-display-a-new-image) I was checking.

In a later 247-second run I traced two frames of the P4398 radio list to the same emulated cluster. The services still ran P3853 and the cluster ran SW0088. I used simulated stations. The first frame shows the FM heading fading in. The second shows two station names and 88.3 MHz. Both arrived before I asked the tuner to change stations.

I compared each 1920 × 720 source with the cluster image before opening Audio and with the corresponding image afterwards.

| Source | Nonblack pixels | Already matched before | New exact matches | New matches with the other source |
|---|---:|---:|---:|---:|
| FM heading | 1,012 | 0 | 558 | 0 |
| Station list | 42,932 | 30 | 32,559 | 0 |

The [local PNG counter](results.md#which-pixels-match-a-source-for-the-first-time) reproduces these counts. On the bench I also checked frame order, the active display and 378 comparisons against other source and display pairs. A second pixel-by-pixel implementation produced the same report. This identifies two displayed frames. The check does not cover every frame or measure sound.

### Starting the two interfaces

I compared the two interfaces twice with the same P3853 services and cluster, reversing the launch order for the second pair. I restored the same saved MMI state each time. The [cold start test](results.md#ten-cold-starts-with-the-centre-screen) starts the services from scratch.

I counted console errors mentioning WebSocket during the first 15 seconds. There were 14 in each P4398 run and zero in each P3853 run. The browser observed one local channel per run and recorded no socket errors or closures in that window. All four runs later confirmed the cluster display state.

Three runs passed the 180-second continuity check. One P4398 run had a graphics error. The second P4398 run passed with the same 14 messages, so the console count alone cannot explain the graphics failure.

## Read your own configuration locally

The [reader](../tools/mmi_config.py) uses the Python 3.8+ standard library. Run it from the repository root. It reads local UTF-8 text files up to 1 MiB each and prints selected fields as JSON. It makes no network requests.

### Try a comparison without firmware

Run this example in a shell with Python 3. It creates two temporary files, compares them and removes them when the example finishes.

```sh
python3 - <<'PY'
import json
from pathlib import Path
import subprocess
import sys
import tempfile

with tempfile.TemporaryDirectory() as folder:
    before = Path(folder) / "before.json"
    after = Path(folder) / "after.json"
    config = {"screen": {"esogfx": {"displayableID": 93}}}
    before.write_text(json.dumps(config), encoding="utf-8")
    config["enabledFeatures"] = {"altScreen": False}
    after.write_text(json.dumps(config), encoding="utf-8")
    subprocess.run([sys.executable, "tools/mmi_config.py", "--compare", "--carplay",
                    str(before), str(after)], check=True)
PY
```

Look for `carplay.alternate_screen` under `changed`. The first file omits the field (`null` in the output), and the second sets it to `false`. The video surface stays at 93. Three settings remain `unspecified`. These sample files illustrate the output format. They contain no measurements from a car.

### Read files from one package

Keep your own files outside the clone. Use files you are entitled to read, all from the same package and variant. Replace the paths below with your own. Omit an option to leave that section out.

```sh
python3 tools/mmi_config.py \
  --manifest /path/to/main.mnf \
  --carplay /path/to/dio_manager.json \
  --android-auto /path/to/gal.json
```

A missing **optional** setting appears as `null` in a single report. Required fields still have to be present. For example, the CarPlay reader expects a numeric `screen.esogfx.displayableID`. An explicit `null` for `altScreen` is invalid. The reader reports input errors with exit code 2.

The manifest reader recognises specific MHI3 and MPR3 train formats with a four-digit MU field. A train listed in the [wider model index](#reading-the-model-index) can be outside that scope. The reader cannot check whether files from different paths belong together.

### Check the display IDs and layers

For the display tables and layer lists, add the following options or use them on their own.

```sh
python3 tools/mmi_config.py \
  --display-manager /path/to/displaymanager.json --layers /path/to/layerconfig.json \
  --carplay /path/to/dio_manager.json --android-auto /path/to/gal.json
```

Look at `display_manager.surface_ids.phone_video` and `display_manager.display_ids.hud_ethernet` separately. [Both can read 93](#does-93-send-the-phone-map-to-the-head-up-display). With either display option, the CarPlay section also checks whether the named destination is `Driver_Display` and the layer is `Layer_Media_Base`.

The reader checks selected names only. It reports `null` for a missing ID or layer list. Within an existing group `0` list, `true` means the layer is present and `false` means it is absent. Other groups are outside this check.

### Compare two packages

Use `--compare` with two files per option. Replace `../before` and `../after` with your own directories. Give the earlier package first on every line. Omit an option if you only have one of its two files.

```sh
python3 tools/mmi_config.py --compare \
  --carplay ../before/dio_manager.json ../after/dio_manager.json \
  --android-auto ../before/gal.json ../after/gal.json \
  --display-manager ../before/displaymanager.json ../after/displaymanager.json \
  --layers ../before/layerconfig.json ../after/layerconfig.json
```

For C3 index 9 I get **nine changed fields** and 27 unchanged. Five changes come from the smartphone settings. The other four are the native guidance surface and the three layer lists described above.

Add `--manifest ../before/main.mnf ../after/main.mnf` to include the software train and MU version. If you have only the two manifests, you can still compare their package and component versions.

```sh
python3 tools/mmi_config.py --compare --package-version --components \
  --manifest ../before/main.mnf ../after/main.mnf
```

In the two files I checked, `manifest.mu_version` changed from `3853` to `4398` and `manifest.package_version` from `1.0.11920` to `1.0.17208`. Both flags are optional and also work with a single manifest.

`--components` reads only the [five names above](#which-components-changed-in-4398). Look for `manifest.components.SpeechApp` under `changed` and `manifest.components.HmiRes` under `unchanged`. An absent component reads as `null`. The reader rejects duplicate entries for a selected name or a version without three numeric parts. It reads no image files.

The report groups the selected fields by outcome.

| Group | How to read it |
|---|---|
| `changed` | Each entry has a `before` and an `after` value. For P3853 to P4398, `carplay.alternate_screen` goes from `null` to `false`. Only the second package explicitly disables it. |
| `unchanged` | Both files specify the same value. For example, `android_auto.video_surface` is 93 in both packages. |
| `unspecified` | Neither file contains the setting. The reader leaves its value open. |

If you only have the car, [identify the view on your cluster](https://al0x99.github.io/audi-mmi-cockpit/navigation/) and [share what you observed](https://github.com/al0x99/audi-mmi-cockpit/issues/new?template=navigation.yml). Leave out vehicle identifiers, files, logs and location data.

## Contribute a record

For a public source, edit [`models/records.json`](models/records.json). Use a unique lowercase `id` with letters, digits and hyphens. Link to the exact post or publication and summarise only what it establishes. Record known model years as integers in ascending order. Omit the list if the year is unknown.

1. Choose `kind: "version"` for a software reading on one model. Choose `owner` for an observed display result or `question` for an unanswered setup. See the [evidence types](#reading-the-model-index).
2. Keep the four-digit `version` as a string, including leading zeros. Use `train` instead for a full identifier, or `release` for a [combined version](#versions-with-dots-and-an-optional-suffix). Add `muVersion` alongside a train only when a source gives it separately. A `question` accepts neither `release` nor `muVersion`, so put those readings in a separate `version` record.
3. For an owner report, group [each app and its display results](#reading-a-phone-report) in a single setup. A missing MMI reading (`"version": null`) needs a model year plus either an app version or HUD observations that differ between two setups. For the HUD comparison, name the `app` in each setup. Leave out `mmiBuild` in this case.
4. [Rebuild the tables](../README.md#questions-and-contributions) and review the changed rows. A new model or year count can also change the picker. Keep private files and personal details out of the submission.
