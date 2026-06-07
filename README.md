# MolmoMotion Blog Visuals

Source visuals (figures, prediction clips, and comparison clips) for the MolmoMotion blog post.

## Naming convention (important)

**A leading numeric prefix marks an item as selected for the blog post, and the number is its display order — `0_` is first, then `1_`, `2_`, and so on.**

Items **without** a prefix are extras: they are not currently placed in the post but are kept as options in case we want to add more later.

The prefix applies to whatever the unit of selection is in each folder:
- `droid_prediction/` and `video_gen/` → the prefix is on the **file** name.
- `model_prediction/` → the prefix is on the **subfolder** name.

Example: in `droid_prediction/`, `0_towel.*` and `1_pot_lid.*` are used in the post (towel first, lid second); `hang_cloth.*` and `pick_toy.*` are spares.

## File formats

Every clip is provided as both **`.gif`** and **`.mp4`** (same name). Use the `.mp4` on the web (smaller, smoother; H.264 / `yuv420p`, web-ready). Static figures are provided as **`.pdf`** (vector source) and **`.png`** (transparent raster). `.m4v` files are Apple-flavored copies of the same `.mp4`.

## Cream-background versions (`cream_bg/`)

`cream_bg/` holds copies of every clip that had a **white background**, recolored so the background is **`#FAF2E9`** (the AI2 cream) instead of white, so they blend into a cream page. It **mirrors the original folder structure**, and contains **only the recolored clips** (both `.gif` and `.mp4`, plus `.m4v` where one exists). The originals in the main folders are left untouched.

- **Included** (white-bg clips): all of `model_prediction/`, the figure animations `teaser` and `pipeline`, and their white-bg sub-clips in `vids/` (`task_uncropped`, `task_cropped`, `video_gen_tracks`, `camera_parameters`, `final_3d_tracks`, `raw_3d_tracks`).
- **Not included** (already non-white): all of `droid_prediction/` and `video_gen/`, and the real-footage `vids/` clips (`video`, `2d_track`, `depth_map`, `robot_*`, `video_gen_*cropped`).
- **How**: a per-channel multiply that maps white → `#FAF2E9` (no keying artifacts; a slight uniform warm cast on the content). GIFs land essentially exact; MP4s land within a few levels due to H.264 chroma rounding.

## Directory layout

```
MolmoMotion_Blog_Visuals/
├── teaser_figure/          Hero/teaser figure
│   ├── teaser.pdf / .png       static figure (vector source + transparent PNG)
│   ├── teaser.gif / .mp4 / .m4v animated version
│   └── vids/                    raw clips composited into the figure
│
├── architecture_figure/    Model architecture diagram
│   └── model_arc.pdf / .png     vector source + transparent PNG
│
├── pipeline_figure/        Data annotation pipeline diagram
│   ├── pipeline.pdf / pipeline_transparent.png  static figure
│   ├── pipeline.gif / .mp4 / .m4v               animated version
│   └── vids/                                     raw clips for the figure stages
│
├── model_prediction/       3D motion-forecasting demo clips (prediction only)
│   ├── caption.txt              clip-name -> caption (prefix stripped)
│   ├── 0_hot3d_rotatebowl/      used, 1st        (rotate_bowl.gif/.mp4 + first_frame)
│   ├── 1_egodex_clean/          used, 2nd        (clean.gif/.mp4 + first_frame)
│   ├── 2_davis_carturn/         used, 3rd        (car_turn.gif/.mp4 + first_frame)
│   ├── 3_davis_flamingo/        used, 4th        (flamingo.gif/.mp4 + first_frame)
│   ├── egodex_picknplace/       spare
│   └── hot3d_keyboard/          spare
│
├── droid_prediction/       Robotics (DROID) prediction clips
│   ├── caption.txt              clip-name -> caption (prefix stripped)
│   ├── 0_towel.*                used, 1st  ("take cloth out of container")
│   ├── 1_pot_lid.*              used, 2nd  ("move lid on pot")
│   ├── hang_cloth.*             spare      ("hang the cloth")
│   └── pick_toy.*               spare      ("move white object into container")
│
├── video_gen/              Video-generation comparison clips
│   ├── captions.json            per-scene caption, the 3 method gifs, and notes
│   └── <scene>__<method>.gif/.mp4   method in {cogvideo, das, wan14b}
│       ├── 0_davis__flamingo__*             used, 1st
│       ├── 0_/1_ hot3d__clip-003020_...__*  used, 2nd
│       └── (davis__pigs, hot3d__clip-002156, stereo4d__Lc0RWV0j-...)  spares
│
└── cream_bg/               White-bg clips recolored to #FAF2E9 (mirrors structure)
    ├── model_prediction/...     recolored prediction clips (.gif/.mp4)
    ├── pipeline_figure/...       recolored pipeline + white-bg vids
    └── teaser_figure/...         recolored teaser + white-bg vids
```

## Caption files
- `model_prediction/caption.txt` and `droid_prediction/caption.txt` use the format:
  ```
  <clip_name>:
  <caption>
  ```
  with the numeric prefix stripped from `<clip_name>` and a blank line between entries.
- `video_gen/captions.json` keys each scene to its `caption`, the three method `gifs`, and a `things to notice` note per method.
