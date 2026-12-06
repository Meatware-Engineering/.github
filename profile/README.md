# Meatware Engineering

Experimental, unofficial tools. Each project is built and checked by its
maintainers; none of them is affiliated with or endorsed by the vendors whose
products they extend.

## Projects

### Syx Browser · beta

An unofficial browser compatibility layer for [Songs of Syx](https://store.steampowered.com/app/1162750/Songs_of_Syx/).
Game Java code runs in the browser through CheerpJ, and the adapter maps the
game's LWJGL calls to WebGL 2 and Web Audio.

A purchased, locally installed copy of the game is required. Basic play, saves
and short battles have been exercised in the browser; this is a beta and not a
claim that every mechanic or a long campaign works. Not affiliated with or
endorsed by Gamatron AB or Leaning Technologies.
[Source and limitations](https://github.com/Meatware-Engineering/Syx-Browser)

### DSH AnnotateAnything

An unofficial [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) plugin:
point at interface elements, add comments, and send cropped screenshots and a
numbered comment list into the current conversation. English and Russian UI.
MIT licensed.
[Source and install](https://github.com/Meatware-Engineering/DSH-AnnotateAnything)

### ComfyUI HDR Preview

An experimental ComfyUI custom node that previews already HDR-encoded images in
the browser, using ComfyUI's existing AVIF encoder with HLG and PQ metadata. It
does not convert SDR images to HDR and adds no Python dependencies. MIT licensed.
[Source and compatibility notes](https://github.com/Meatware-Engineering/ComfyUI-HDR-Preview)
