# Brand Film Director for Lumina

[简体中文](README.md) · **English**

Turn a brand brief, product assets and a selected reference film into a storyboard, shot prompts and editable clips on BytePlus Lumina Canvas. Each reference has a stable library ID, a link to its original post and a local file status.

[Download the Skill and video library](https://github.com/XianlinLu/lumina-brand-video/releases/latest/download/lumina-brand-video.zip) · [Skill instructions](SKILL.md) · [Reference catalog](library/catalog.json)

## First project

1. Extract the ZIP and open `library/index.html` in a browser. Search by title or reference ID, play a film and note the moment you want to study.
2. Open your project in [Lumina Canvas](https://ai.byteplus.com/lumina/en/ai-canvas). Add your product photos, logo and the selected MP4. Paste the body of [SKILL.md](SKILL.md) into Canvas Agent, followed by the brief. For a file-based agent, load the extracted `lumina-brand-video` folder as a skill.
3. Specify whether you need a storyboard, an editable draft or an exported film. Check the result against the supplied product photos, logo and approved copy. See the [canvas execution notes](references/lumina-canvas.md) for shot generation and editing.

**Example brief to paste into Canvas Agent**

> Create a 15-second vertical launch film (9:16) for Zheguang, a folding desk lamp for nighttime readers. Show how the arm folds. Use my side view and hinge close-up to preserve its construction. Study R04 at 16.6–21.8 seconds for the move from a person holding the product to a product-led frame. Connect the warm light on a page to the lamp body. Finish with my supplied logo. First deliver a timed storyboard and a prompt for each shot. Reply in English.

[Four-shot worked example](references/lamp-brief.md) · [Timecoded notes on four reference films](references/reference-cuts.md)

## Video reference library

The source is the Xiaohongshu creator 马里亚纳仇人（有课）. The profile showed 72 video cards, including two pinned entries repeated in the feed. Deduplication by post ID produced **70 works**. This snapshot contains **25 verified MP4 files** and **45 source-only entries**. Coverage reflects posts visible during collection. [Creator profile](https://www.xiaohongshu.com/user/profile/641436fd00000000110227ef)

| File | Use |
| --- | --- |
| [Offline library](library/index.html) | Open after extraction to filter by title, reference ID or availability. The interface supports English and Chinese. |
| [Reference catalog](library/catalog.json) | Original title, reference ID, source and local availability. Saved files also include duration, dimensions, audio presence, byte count and SHA-256. |
| [Video files](library/media/) | Named by Xiaohongshu post ID, preserving the encoding and audio of the web playback version. |

Credit for the reference films belongs to the original creator. Use the collection to study creative choices. Build new brand films from the project’s own product assets, approved copy and cleared audiovisual materials.
