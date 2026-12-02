# The Data page's hub cards: pictures and how they are made

`../hydroai-data-page.html` is the text of the one HTML Embed that makes up hydroai.net/data. Its hub has
one card per dataset, and each card opens with a short silent loop from `../media/` (`<name>.webm`,
`<name>.mp4`, and `<name>.jpg`, the first frame, shown before the loop plays and to visitors who asked for
reduced motion). The words on a picture are in the card's `data-caps` attribute, as `[seconds, text]`
pairs; when a loop is re-made, its caption times must be re-made with it.

The loops kept here are 768 × 432 and about ten to twenty-one seconds long (`hdca-v3` 10.5 s, `cvs-v2` 17.75 s, `et-v4` 20.6 s). They are made
from what the portals themselves publish,
one settled frame at a time, with software drawing (no graphics card needed).

| Card | What it shows | Made by |
|---|---|---|
| `cvs-v3` (the card's loop since 2026-11-23 05:24:25 UTC, and the home reel's as `cvs-wide-v3`) | `cvs-v2` with the Copernicus notice "Contains modified Copernicus Sentinel data 2026" in a small box at the top right, beside the 1 km cell, while the Sentinel-1 scene shows (from its wipe at 14.1 s to the end); the lab head chose this on 2026-11-23. Frames 0 to 337 and the timeline are `cvs-v2`'s, byte for byte | `make_cvs_v2.py` as it is now (`CVS_NOTICE=0` draws `cvs-v2`) |
| `cvs-v2` (the card's loop from 2026-11-22 14:02:30 UTC until cvs-v3; nothing plays it now, the files stay for going back) | The Hampyeong 1 km cell in three parts. One flight day (25 May 2026) through the drone's four sensors: true colour, NDVI, thermal infrared, LiDAR surface height. Then the season to 28 October, one day a frame: the nearest clean flight as the picture, each ground station a dot in the colour of its soil moisture that day (the portal's scale), and a chart of every station's daily series, their mean and the daily rain. Then back to the whole cell and 2 km round it: HLS NDVI (30 m), Sentinel-1 VV (10 m), and NISAR soil moisture (beta) as 200 m cells over the drone picture, all 47 stations marked; 17.75 s | `make_cvs_v2.py`, from the Hampyeong portal's `data/uav/` and `data/satellites/` layers, `data/in_situ/stations.csv` and `daily_sm.json`, and `data/models/GPM_IMERG.csv` |
| `cvs` (the first version, the card's loop until 2026-11-22; nothing plays or shows it now, and the files stay for going back: ask this repository's and the home page's sessions before removing them) | The cell in the drone's true colour, ten flights from bare fields to harvest (2026), the 47 ground stations marked | `make_cvs.py`, from the Hampyeong portal's `data/uav/` layers and `data/stations.csv` |
| `et-v4` (the card's loop since 2026-12-02 03:04:04 UTC; the lab head: "카드 영상에 일본 넣어") | The globe with ET over all land, then down to France, across to Japan, over to the Korean Peninsula and into one 30 m sample area (Pyeongchang), mean annual ET; 20.6 s | `cap_et_v4.py`, from a local preview of the Prithvi-ET portal on its **public** copy of the tiles (four regions since 2026-12-01; the Carmel River area is never in view) |
| `et-v3` (the card's loop from 2026-11-21 until 2026-12-02 03:04:04 UTC; **still played by the home page's reel**, so the files stay) | The same without Japan; 17.7 s | `cap_et_v3.py`, as above; it checks for exactly two regions, so it no longer runs on the public copy as it is |
| `et-v2` (the ET card until 2026-11-21, and the home reel's until it changed to et-v3 that day; nothing plays it now, the files stay for going back) | The same without France: globe, Korean Peninsula, Pyeongchang; 13.7 s | `cap_et.py`, as above |
| `hdca-v3` | The globe turning briskly with the record-mean soil moisture, then into the Amazon basin, whose soil moisture plays month by month (April 2015 to December 2025) while a chart draws the basin's monthly area mean over it | `amazon_series.py` (the area means), `cap_hdca_amazon.py` (raw frames, from a local preview of this portal), then `compose_hdca_amazon.py` (box, chart, dissolve) |
| `hdca` (first version, retired) | The globe turning once: soil moisture, then vegetation optical depth, then the effective scattering albedo (record means) | `cap_hdca.py` then `blend_hdca.py` |

```bash
# Python with playwright (chromium installed), numpy, Pillow; ffmpeg with libx264 and libvpx-vp9.
# cvs-v2 — 426 frames at 24 a second; also needs matplotlib. The tool draws whatever the Hampyeong checkout holds, and a data
# refresh can wait there unpushed: first see that the checkout is what is published (both commands must print nothing)
git -C ~/orca/projects/hampyeong-cal-val status --porcelain -- data
git -C ~/orca/projects/hampyeong-cal-val fetch -q && git -C ~/orca/projects/hampyeong-cal-val diff --stat origin/main -- data
python make_cvs_v2.py ~/orca/projects/hampyeong-cal-val frames/cvs2        # add 'test' for a handful of frames
./encode.sh frames/cvs2 cvs-v3 ../media 29 42 768 24       # about 0.8 MB each for mp4 and webm (CVS_NOTICE=0 and the name cvs-v2: the loop of 2026-11-22)
# the larger loop for the home page's reel (1280 × 720; kept in the water-quality portal's repository as embed/media/cvs-wide-v2.*):
#   CVS_SCALE=1.3333333333 python make_cvs_v2.py ~/orca/projects/hampyeong-cal-val frames/cvs2w; ./encode.sh frames/cvs2w cvs-wide-v3 <that folder> 29 42 1280 24
# each size takes about a minute in one process; CVS_RANGE=<from>:<to> (see the tool's header) splits the frames over several
# the first loop (cvs) — 15 frames a second: ten flights, each held 10 frames and cross-faded over 8
#   CVS_FPS=15 CVS_HOLD=10 CVS_FADE=8 python make_cvs.py ~/orca/projects/hampyeong-cal-val frames/cvs; ./encode.sh frames/cvs cvs ../media 29 42 768 15

# et — the Prithvi-ET preview must serve the public copy of the tiles (see that repository's notes):
#   in the portal repository, python dev_server.py --data <folder holding prithvi-openet-tiles-1 …, -fr-1 …, -jp-1 … and -carmel-1> --port 8791
python cap_et_v4.py "http://127.0.0.1:8791/?data=/data/prithvi-openet-tiles-1/&intro=0" frames/et4       # add 'test' for a handful of frames
#   495 frames, about 1.4 s each in one process; FROM:TO after the folder draws only those, so three processes (0:165 165:330 330:495) take 6 to 7 minutes
./encode.sh frames/et4 et-v4 ../media 31 44 768 24        # 495 frames at 24 a second
# the loop before Japan (et-v3, 2026-11-21): python cap_et_v3.py … frames/et3; ./encode.sh frames/et3 et-v3 ../media 31 44 768 24 (425 frames)
# the loop before France (et-v2): python cap_et.py … frames/et; ./encode.sh frames/et et-v2 ../media 31 44 768 24

# hdca-v2 — this portal's preview (dev_server.py --port 8792); needs the pmtiles package besides the above
python amazon_series.py ../../data amazon_sm.json          # area means of the Amazon box from the portal's own fields (kept here)
python cap_hdca_amazon.py "http://127.0.0.1:8792/?intro=0&data=/data/" frames/hdca/raw      # add 'test' for a handful of frames
python compose_hdca_amazon.py frames/hdca/raw amazon_sm.json frames/hdca/final
./encode.sh frames/hdca/final hdca-v3 ../media 30 44 768 24    # the maps change every frame, so CRF a step higher: ~0.7 MB mp4, ~1 MB webm
# the first HDCA loop, retired: cap_hdca.py BASE frames/hdca0; blend_hdca.py frames/hdca0 frames/hdca0/final; encode.sh … hdca …
```

`encode.sh FRAMES NAME OUT CRF_H264 CRF_VP9 WIDTH FPS` writes the three files. The sizes to expect are
0.4 to 0.7 MB a loop; a loop of detailed imagery that also drifts or zooms the whole time grows past 1 MB,
which is why the drone picture stands still and only the seasons and the station rings move (in `cvs-v2` it moves
twice, each time for under a second, between the loop's three parts: 0.8 MB).

Rules these pictures keep, and a re-made one must keep too:

- **Only what is published.** The ET loop is drawn from the public copy of the tiles (120 m, and 30 m inside
  the sample areas), never from the lab's full set, and it goes to 30 m only inside a sample area.
- **The background on the ET globe is named on the picture.** The lab head asked (2026-11-17) for the loop
  to open on the globe with ET over all land, as the portal itself does, and for the 30 m part to be
  Pyeongchang. Outside the Korean Peninsula those colours are the portal's background layer, another product
  (MOD16A2GF), so the card says so for as long as it shows: its first caption ("Global background: MODIS ET
  (MOD16A2GF)", also the words on the still picture). Keep it when the captions are re-timed or the card is
  re-worded. (The card's credit line that also named it went with all the cards' credit lines; see below.) The first version of the loop
  (`et.*`, the morning of the same day) had switched the background off instead. Since France went up (2026-11-21, `et-v3`)
  the loop comes down on France before it goes to Korea. Since Japan went up (2026-12-02, `et-v4`) it goes from France
  across to Japan and slides over to the peninsula without leaving the map; the globe still shows three times, and the
  background's caption comes back each time: at 0 s, 5.2 s and 19.6 s. The region captions start when the region fills
  the frame (France 3.0 s, Japan 9.0 s, and the peninsula 11.4 s, as the view slides over to it), not while the globe
  with the background is still what one mostly sees.
- **A re-made loop gets a new file name** (`et-v2`, `et-v3`, `et-v4`), so that a cached copy of the old picture never plays
  under the new captions. The old files go once the new text is live **and nothing else plays them**: the home
  page's reel (the hero embed on hydroai.net, kept in the water-quality portal's repository, `embed/home/`) plays
  loops from this folder with its own caption times (`et-v3` until its entry is changed). Ask the home-page
  session before removing a loop.
- **No credit lines on the cards (the lab head, 2026-11-17 afternoon: "모든 섹션카드 background ET: ~, imagery @Esri, 이거 지워").**
  The ET, HDCA and TCA loops show Esri World Imagery; the `.hd-credit` lines that named it (and MOD16A2GF on the
  ET card) were taken off the cards and the rule removed from the embed. The attribution stays where the maps are:
  each portal's own attribution control, and here. The ET card's first caption still names MOD16A2GF.
- **Clean flights only.** `make_cvs.py` lists ten flights; several others have colour artefacts over the
  forest and one is a false-colour composite. `make_cvs_v2.py` lists the eight of them that fall in the stations' season (`FLIGHTS`).
- **The validation site's chart is the portal's own series.** `cvs-v2` draws `data/in_situ/daily_sm.json` as the Hampyeong
  portal publishes it (refreshed there on 2026-11-22: every station's record reaches 28 October 2026; in the chart's window
  45 to 47 of the 47 stations report each day), in the portal's own colour scale. The satellites' dates in the captions
  are read from the portal's catalog; the drone day (`DAY1`), the season (`D0`, `D1`: 25 May to 28 October 2026), the clean
  flights (`FLIGHTS`) and the three scenes (`HLS`, `S1`, `NISAR`) are set at the top of `make_cvs_v2.py`. Run again on a
  grown series, the tool makes the same loop. To follow the series, move `D1` (to a day up to which every day has at least
  40 stations, which the tool checks, and has rain in `GPM_IMERG.csv`); the loop gains a frame a day, so take its length and
  the caption times and words from the `timeline.json` the tool writes. NISAR's soil moisture is a beta product and the
  caption says so; the loop does not set the stations against it.
- **What `cvs-v2` shows from others, and what each asks for.** The Sentinel-1 scene (VV, 12 Oct 2026; from 14.1 s to the end
  of the loop, full frame and then dimmed round the NISAR cells) is modified Copernicus Sentinel data, and the Copernicus
  licence asks whoever shows it to the public to give the notice "Contains modified Copernicus Sentinel data 2026". On
  2026-11-23 the notice was on neither the card nor the Hampyeong portal. The lab head chose (2026-11-23) to have it in
  the picture, small, while the scene shows: `cvs-v3`; the Hampyeong portal's Sentinel-1 and HLS layers carry it in the
  map's attribution since the same day. The other sources ask to be cited, not for a notice: the HLS scene is the Landsat-based
  L30 product (NASA LP DAAC, doi:10.5067/HLS/HLSL30.002), NISAR's soil moisture the beta release (NASA/JPL/NISAR, ASF DAAC,
  doi:10.5067/NIL3SME2-B1), the rain GPM IMERG V07 (NASA, through Earth Engine).
- **No `hd-fill` on the validation site's card.** Its chart reaches from edge to edge, and in the page's row layout
  (windows 761 to 1180 px wide) that class crops a picture to its box. The chart sits at the top of the picture because
  the caption chip covers the foot of it on small cards.
- **The Amazon on the HDCA card is an area mean the viewer can check.** The box is 74–50°W, 13°S–3°N (3,747 cells of
  36 km with data); its monthly and daily means come from the portal's own published fields (`amazon_series.py`), and
  the dashed line is the box's record mean. The lab head asked (2026-11-17) for the HDCA card to turn, come down on
  the Amazon with soil moisture showing, and make much of that region's time series; later the same day, for the
  opening turn to be quicker (`hdca-v3`: the turn 1.7 s, the zoom 1.7 s, the Amazon stage from 3.3 s).
- **The numbers on the cards are the portals' own** (the Hampyeong About tab's station and sensor counts,
  each portal's header facts, the papers' status). When a portal's numbers change, change its card.

## After a loop is re-made or a card is changed: run both checks before publishing and again on the live page

```bash
python check_captions.py                      # the live page; or give the address of a local copy
python check_playback.py                      # the same; a second argument picks firefox or webkit
```

A caption is one line in a chip no wider than the picture minus 24 px, and anything longer is cut off with
an ellipsis; on a phone the picture is about 320 to 350 px wide, so about 47 characters is the limit. The
script puts every `data-caps` text of every card into its chip at eight window widths (2048 px down to a
360 px phone) and says which are cut off, and whether each credit line stays inside its picture. It found
the first Amazon caption cut off at 390 px on the day it was written (2026-11-17).

`check_playback.py` looks at the behaviour: every loop plays; every caption in a card's `data-caps` is shown
at some point of its loop (one timed past the loop's end never is); opening a dataset hides the hub and stops
the loops, and coming back starts them again; the page throws no script error; and with reduced motion no
video is fetched and each still picture carries its card's first caption. A loop plays only while its card is
on screen, so the test window is 2048 px wide, where all cards are in one row: widen it if the hub grows.
Console errors are listed but not counted, because a portal opened by the test may log its own (the
Hampyeong portal asks for station photos that do not exist).
