# Brand Story Film Director for Lumina

[简体中文](README.md) · **English**

Upload one brand image and enter a sentence about a mood, idea or story. Lumina Canvas Agent can animate the shapes in a logo, poster or package using the MULTRA case, or match a narrative reference from the 71-film library. It generates the shots, edits the sequence and exports a playable film.

[Download the Lumina Skill import ZIP](https://github.com/XianlinLu/lumina-brand-video/releases/latest/download/lumina-brand-video.zip) · [Download all 71 videos and the offline library](https://github.com/XianlinLu/lumina-brand-video/releases/latest/download/brand-film-library.zip)

## Use it in Canvas

1. Select **lumina-brand-video.zip** in the Skill importer. If it asks for a folder, extract the ZIP and select the `lumina-brand-video` folder containing `SKILL.md`. The import ZIP contains only `SKILL.md` and `references`. The bilingual README and full media manifest are available on GitHub. The offline video library is a separate download and does not need to be imported.
2. Enable the Skill on a canvas, attach a brand image and describe the idea or story in your own words. Audience, length, aspect ratio and closing copy are optional.
3. The agent matches the story to a reference, maps its timecoded visual decisions to a storyboard and proceeds through generation and editing. Complete any model or credit confirmation shown by your workspace.

> Attach your brand image and try “Bring the different ideas together. Follow the MULTRA case and make a playful 15-second motion piece that finishes on my original brand image.”

> I’ve uploaded the Night Page logo. We help people who work late find a few quiet minutes to read. The story is about someone missing the last bus and realizing the next ten minutes belong to them. Choose a reference film and make a 20-second vertical brand film in its visual style. Use my logo on the end card.

## Where the references come from

R01–R70 each include three timecoded visual observations. R71 pairs the supplied MULTRA brand image with its 60-second target film. Seven sequences cover the change from dots on paper to layered 3D shapes, a drawing machine and the final original logo. The card includes a separate 15-second adaptation brief. [MULTRA case study](references/multra.md) · [All references](references/library-index.md) · [Narrative storyboard](references/example.md)

For **direct video conditioning**, the selected MP4 must also be accessible to a compatible model. Add a numbered clip to the canvas, or have the workspace owner build a Skill ZIP with resource references for all 71 clips once. End users still provide one image and a sentence. The agent prioritizes available footage on supported nodes and uses the cards when footage is unavailable. Visual fidelity depends on the model, the available reference inputs and the new story.

## Connect the videos to a workspace

Extract the video library and open `library/index.html` to browse by reference ID or visual approach. The videos retain the supplied audio and visuals and are named `R01.mp4` through `R71.mp4`. Checksums are in the [media manifest](library/catalog.json).

With an authenticated Lumina CLI and Python 3.9+, run the following from the extracted `library` directory. Replace the Skill ZIP path with its actual location. The helper stages the 71 videos in the current Lumina account and writes the returned resource references into a new text-only Skill ZIP. Reuse the output path to resume in the same workspace. Choose a new output path when switching accounts or workspaces.

```sh
python3 connect_library.py /path/to/lumina-brand-video.zip --output ./my-workspace-skill.zip
```

Import `my-workspace-skill.zip` into that workspace. Compatible canvas nodes can then reference the media by its recorded resource ID. Keep the workspace ZIP and its SQLite checkpoint private. [Official Lumina CLI](https://ai.byteplus.com/lumina/en/cli)

R01–R70 are credited to 马里亚纳仇人（有课）. R71 was supplied as a separate example. Its original input image is at `library/inputs/R71.png` and its target film is at `library/media/R71.mp4` in the offline ZIP.
