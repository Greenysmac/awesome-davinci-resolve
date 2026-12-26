# Awesome DaVinci Resolve [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve) plugins, tools, and resources.

Community-curated by [/r/colorists](https://reddit.com/r/colorists) and [/r/davinciresolve](https://reddit.com/r/davinciresolve).

## How entries are chosen

For GitHub-hosted tools, we include a repository if it has **10 or more stars**, or **at least 2 stars and activity within roughly the last two years**. Community submissions (via the form or a pull request) are always included regardless of stars. Non-GitHub resources (vendor sites, stores) are judged on relevance rather than stars.

If a tool isn't listed yet, it hasn't been rejected on merit; it may simply be below this threshold for now and will be reconsidered on a future pass. Please still submit it; maintainer discretion always wins over the automatic threshold. Star counts and "updated" notes reflect the most recent sync and will drift over time.

## Contents

- [AI & Automation Tools](#ai-automation-tools)
- [Audio Plugins](#audio-plugins)
- [DCTLs](#dctls)
- [OFX/Video Effects & VFX Suites](#ofx-video-effects-vfx-suites)
- [Templates, Macros, & Scripts](#templates-macros-scripts)
- [Workflow & Integration Tools](#workflow-integration-tools)
- [Subtitles & Captions](#subtitles-captions)
- [Gen Media](#gen-media)
- [Linux](#linux)
- [Hardware & Control Surfaces](#hardware-control-surfaces)
- [Database & Project Server Tools](#database-project-server-tools)
- [Development Resources](#development-resources)
- [Updates](#updates)
- [Community Attribution](#community-attribution)
- [Contributing](#contributing)

## AI & Automation Tools

*AI-powered tools for automating editing, captions, and footage search.*

- [arkiv](https://github.com/vulture-s/arkiv) - Open-source AI metadata layer with semantic footage search (English, Chinese, Japanese) and a DaVinci Resolve plugin: import clips with rating-based color (GOOD/NG/Review) and drop frame markers from search hits. ExifTool integration; 100% local, MIT licensed. *(by vulture-s)* `Free` `macOS, Windows, Linux` <sub>(⭐ 81 · updated 2026-11)</sub>
- [AutoCut](https://www.autocut.com/en) - Automates captions, adds zooms, B-roll matching, removes silences/repetitions. Auto-edits podcasts. `Paid`
- [BadWords](https://github.com/veritus-git/BadWords) - Free, offline text-based editing plugin for DaVinci Resolve. Transcribes audio with verbatim accuracy to catch stutters, compares your recording against your written script to highlight retakes and bloopers, and automatically cuts silence to build a clean timeline with one click. *(by Szymon Wolarz aka veritus)* `Free` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 45 · updated 2026-11)</sub>
- [Family Travel Editor](https://github.com/denyakortunov/family-travel-editor) - An AI agent skill for cataloguing and planning travel films; experimental. *(by Denis Kortunov)* `Free` `macOS` `Open source (MIT)` <sub>(⭐ 20 · updated 2026-11)</sub>
- [FireCut](https://firecut.ai/pricing/davinci-resolve) - AI auto-editing inside Resolve: removes silences, adds captions and zooms. Has a free tier. `Paid` `macOS, Windows, Linux` `20+`
- [Jumper](https://getjumper.io) - AI-based search tool for project footage to find specific visual moment or spoken word. `Paid`
- [metafootage](https://github.com/WDegan/metafootage-davinci-resolve) - Generate footage keywords and descriptions using Gemini or OpenAI. Selected frames are sent to the provider; API usage may cost extra. *(by WDegan)* `Free/Paid` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 5 · updated 2026-01)</sub>
- [Reelary](https://reelary.app/can/davinci-resolve-search-footage) - Search your own footage by describing the shot (local AI), then send EDL or FCPXML to Resolve. *(by Reelary)* `Free/Paid` `macOS, Windows`
- [Sisyphos](https://getsisyphos.com) - Mac app that culls raw footage to the best moments and sends them to a Resolve timeline. *(by ChriAmort)* `Paid` `macOS`
- [StoryToolkit AI](https://github.com/octimot/StoryToolkitAI) - Transcripts/translations powered by NVIDIA+AI. Similar to ScriptSync for Avid. *(by octimot)* `Paid` `Open source (GPL-3.0)` <sub>(⭐ 1085 · updated 2026-07)</sub>
- [Tagger for Resolve](https://tagger.mov) - Tagger is a AI powered keyword generator that makes your footage searchable via smart bins. *(by Paco Higham)* `Paid` `macOS` `19`

## Audio Plugins

*VST/AU audio plugins for mixing, mastering, noise reduction, and effects.*

- [Alex Audio Butler](https://alexaudiobutler.com) - Automated mixing/mastering. Popular for web content creators. `Paid`
- [Auburn Sounds](https://www.auburnsounds.com/index.html) - Gates, dynamics, voice modulation, and spatialization. Cross-platform; offers free versions. `Free/Paid`
- [Chroma Audio](https://haidood.github.io/chroma-release/) - Native Win64 VST3/VST2 and Universal macOS AUv2/VST3 mixing, mastering, and synth plugins for Fairlight (also installable via the MIT Homebrew Cask tap at https://github.com/haidood/homebrew-chroma-audio), including 5 permanently free plugins (ChromaWidener, ChromaTransientShaper, ChromaMirror, ChromaShave, Chroma27), $5 Indie Mix Pack, $15 full lifetime suite, and published SHA-256 checksums. *(by Chroma Audio)* `Free/Paid`
- [GPU Audio](https://www.gpu.audio) - Startup offering GPU-accelerated Audio plugins. `Paid`
- [igorski.nl](https://www.igorski.nl/download) - More music-based, but does offer some effects and reverbs. `Paid`
- [iZotope (RX suite)](https://www.izotope.com) - RX suite is an industry standard for noise reduction. Other audio effects available. *(by iZotope)* `Paid`
- [kiloHearts](https://kilohearts.com/download) - Full of useful plugins (EQ, Gain, Compressor,...) with a friendly UI, the essential is free, what is showcased as Paid is mostly for music producers. *(by KiloHearts AB)* `Free` `macOS, Windows` `Any`
- [Native Instruments](https://www.native-instruments.com/en) - More for music production and synths. Other audio effects available. `Paid`
- [TBProAudio](https://www.tbproaudio.de) - EQs, Meters, and limiters. `Paid`
- [Valhalla DSP](https://valhalladsp.com/plugins) - Various reverb plugins. Some free, some paid. `Free/Paid`
- [Various Free Plugins](https://archlinux.org/groups/x86_64/vst-plugins) - Reverbs, synths, and more (Suggested by /u/solonovamax). *(by u/solonovamax)* `Free`
- [ViatorDSP](https://www.patreon.com/ViatorDSP/posts) - Lo-Fi/EQ Plugins. Many available for free. `Free/Paid`
- [Waves](https://www.waves.com) - EQs, compressors, cleanup tools, reverbs, meters. `Paid`

## DCTLs

*DaVinci Color Transform Language plugins for color science and grading.*

- [AgX-Resolve](https://github.com/sobotka/AgX-Resolve) - AgX picture-formation / display transform for Resolve (not a film-look LUT). *(by sobotka)* `Free` <sub>(⭐ 114 · updated 2024-11)</sub>
- [Asim Siddiqui/XtremeStuff](https://github.com/xtremestuff/resolve-dctl) - DCTL provider. *(by Asim Siddiqui)* `Free/Shareware` `Open source (MIT)` <sub>(⭐ 169 · updated 2026-04)</sub>
- [Baldavenger DCTLs](https://github.com/baldavenger) - Free, open source DCTLs related to color science. *(by Paul Dore / Baldavenger)* `Free`
- [CAM16 Colorfulness Scale](https://github.com/dragos10-boss/CAM16-Colorfulness-Scale) - A saturation DCTL that keeps hue and lightness. *(by dragos10-boss)* `Free` `Windows` `Open source (MIT)` <sub>(⭐ 2 · updated 2026-10)</sub>
- [CinePrint35](https://www.tombolles.net/cineprint35) - Film-emulation PowerGrades with native Resolve nodes. Free Resolve can use grades with the Studio-only Grain node disabled. *(by Tom Bolles)* `Paid` `macOS, Windows`
- [Colorist Foundry Filmverse](https://coloristfoundry.com/store) - DCTL provider. `Paid`
- [DCTL (2499 DRT & Fuses)](https://github.com/JuanPabloZambrano/DCTL) - Creative and technical DCTLs and Fusion Fuses, including the 2499 display rendering transform. *(by JuanPabloZambrano)* `Free` `macOS, Windows` <sub>(⭐ 342 · updated 2025-11)</sub>
- [DCTL (diagnostics)](https://github.com/caryknoop/DCTL) - Diagnostic tools for marking and analyzing image changes through nodes. *(by caryknoop)* `Free` `Open source (GPL-3.0)` <sub>(⭐ 31 · updated 2025-01)</sub>
- [DCTL-MLAA](https://github.com/olduvai-jp/DCTL-MLAA) - Morphological anti-aliasing in DCTL and Fuse forms. *(by olduvai-jp)* `Free` `macOS, Windows` `Open source (MIT)` <sub>(⭐ 15 · updated 2026-03)</sub>
- [dctl-utils](https://github.com/ra100/dctl-utils) - Skin-tone indicator DCTL with hue, saturation, and luminance tolerances. *(by ra100)* `Free` `Open source (GPL-3.0)` <sub>(⭐ 23 · updated 2023-12)</sub>
- [Faded-Balancer-DCTL](https://github.com/fabiocolor/Faded-Balancer-DCTL) - Rebalances faded film scans. *(by fabiocolor)* `Free` `macOS, Windows` `Open source (MIT)` <sub>(⭐ 25 · updated 2026-11)</sub>
- [Henry Bobeck DCTLs](https://henrybobeck.com/dctl) - Paid DCTL collection, including [UltimateSaturation](https://henrybobeck.com/dctl/UltimateSaturation). *(by Henry Bobeck)* `Paid` `macOS, Windows, Linux` `19.1+`
- [HotGlueBanjo](https://github.com/hotgluebanjo) - DCTL provider. `Free/Shareware`
- [Iridescent Color](https://iridescentcolor.com/shop) - DCTL provider. `Paid`
- [Kaur Hendrikson](https://store.kaurh.com) - DCTL provider. Noted as "excellent". Has demo/trial versions available. `Paid`
- [LCS-DCTLs](https://github.com/LCS-VSP/LCS-DCTLs) - Creative color-science DCTL collection. *(by LCS-VSP)* `Free` <sub>(⭐ 24 · updated 2023-11)</sub>
- [LUT Tuner](https://cutpointlabs.com/lut-tuner) - A focused .cube LUT editor for manually adjusting the LUT response curve. Can also convert a LUT into a tunable DCTL approximation for Resolve, with fit metrics (mean, p95, max RMSE) and export of the .cube LUT, the DCTL, or both. *(by Cutpoint Labs LLC)* `Paid` `macOS` `21`
- [Moaz Elgabry](https://github.com/MoazElgabry/DCTLs) - Look development and grading tools for resolve (Filmic contrast, Ratio shaper, Localized contrast, hue curve) *(by Moaz Elgabry)* `Free` `macOS, Windows, Linux` `Open source (GPL-3.0)` <sub>(⭐ 72 · updated 2026-09)</sub>
- [Mononodes](https://mononodes.com) - "Awesome DCTL's and Plugins" including Film Emulations, Hue Twist, and Utility DCTLS. Noted as "excellent". `Paid`
- [NamiColor](https://github.com/Wavechaser/NamiColor) - Linearizes film scans and aligns channels for scene-referred grading. Studio required. *(by Wavechaser)* `Free` `macOS, Windows` `Open source (GPL-3.0)` <sub>(⭐ 125 · updated 2024-05)</sub>
- [Nx Color](https://nxcolor.com) - DCTL Tools including ChromaDrift, Liquid Glass, CanvasFlow, and ShadowCast (Realtime 2D GI). `Paid`
- [open-display-transform](https://github.com/jedypod/open-display-transform) - Scene-linear, wide-gamut image rendering for SDR/HDR (OpenDRT); includes Resolve Studio DCTLs. Also by the same developer: [gamut-compress](https://github.com/jedypod/gamut-compress) (out-of-gamut handling, DCTL and Fusion); [Jed Smith](https://github.com/jedypod/) (his other DCTLs). *(by jedypod)* `Free` `Open source (GPL-3.0)` <sub>(⭐ 552 · updated 2026-11)</sub>
- [photographic-dctls](https://github.com/mikaelsundell/photographic-dctls) - Photographic color-science experiments: LogC, Cineon, negative inversion, and tone/color transforms. *(by mikaelsundell)* `Free` `macOS, Windows` <sub>(⭐ 83 · updated 2026-10)</sub>
- [PixelTools](https://pixeltoolspost.com) - DCTL plugins and PowerGrade presets. Noted as "excellent". Has demo/trial versions available. *(by u/jbowdach)* `Paid`
- [protune-transforms](https://github.com/xtremestuff/protune-transforms) - GoPro Protune and GP-Log transforms for managed color workflows. *(by xtremestuff)* `Free` `macOS, Windows, Linux, iPadOS` `Open source (MIT)` <sub>(⭐ 181 · updated 2026-05)</sub>
- [Ravengrade](https://ravengrade.com) - DCTL provider. `Paid`
- [RenderHub DCTLs](https://github.com/Senthil360/RenderHub-DCTLs) - A collection of DCTLs to help with contrast shaping, hue adjustments, and look development. *(by Senthil Manikandan)* `Free` `macOS, Windows, Linux` <sub>(⭐ 27 · updated 2026-11)</sub>
- [resolve_DCTLs](https://github.com/mitkunz/resolve_DCTLs) - Grading DCTLs including Technicolor-style RGB mixing, film saturation, adjustable grey cards, and letterboxing. GPL-3.0. *(by mitkunz)* `Free` `Open source (GPL-3.0)` <sub>(⭐ 23 · updated 2025-07)</sub>
- [Salamifish](https://salamifish.com/demos) - DCTL provider. `Paid`
- [Sven Hegen](https://svenhegen.com/dctls) - DCTL provider. `Paid`
- [Tetra-DCTLOFX](https://github.com/npeason/Tetra-DCTLOFX) - Tetrahedral color manipulation through Resolve's DCTL effect interface. *(by npeason)* `Free` `Open source (MIT)` <sub>(⭐ 203 · updated 2021-03)</sub>
- [Thatcher Freeman](https://github.com/thatcherfreeman/utility-dctls) - Utility DCTL provider. Noted as "excellent". Has demo/trial versions available. `Free/Shareware` `Open source (MIT)` <sub>(⭐ 449 · updated 2026-10)</sub>
- [V-Log-Alchemy](https://github.com/shenmintao/V-Log-Alchemy) - Film-look and color tools aimed at Panasonic V-Log footage. *(by shenmintao)* `Free` `Open source (Apache 2.0)` <sub>(⭐ 450 · updated 2026-08)</sub>

## OFX/Video Effects & VFX Suites

*OpenFX plugins for visual effects, film emulation, grain, diffusion, and color.*

- [AE Fusion 3D Bridge](https://aescripts.com/ae-fusion-3d-bridge) - Transfers supported 3D layouts, cameras, and baked animation between After Effects and Fusion/Resolve. *(by aescripts)* `Paid` `macOS, Windows` <sub>(updated 2026-08)</sub>
- [Akascape](https://www.akascape.com) - Visual effect plugins and Fuses: a paid Gumroad catalog (Pixelsorting, Datamosh, Rutt Etra, VHS, Glitch, SupaScale AI upscaler and more). Also by the same developer: [Rembg-Fuse](https://github.com/Akascape/Rembg-Fuse) (free AI background removal Fuse); [RemObj-Fuse](https://github.com/Akascape/RemObj-Fuse) (free object removal Fuse); [Super-Style-Transfer-Fuse](https://github.com/Akascape/Super-Style-Transfer-Fuse) (free style transfer Fuse). `Free/Paid`
- [Amalgam](https://aescripts.com/amalgam) - Frequency-based image blending OFX. Compatibility lists Resolve 16-21; macOS confirmed. *(by aescripts)* `Paid` `macOS` `16-21` <sub>(updated 2026-09)</sub>
- [Auto-Rename for DaVinci Resolve](https://github.com/neezr/Auto-Rename-for-DaVinci-Resolve) - Auto-rename Fusion MediaIn, Background, Text, and MultiMerge nodes based on their contents. Also by the same developer: [Anchor Point Corners](https://github.com/neezr/Anchor-Point-Corners-for-DaVinci-Resolve) (sets Fusion anchor points to corners and edges). *(by neezr)* `Free` `macOS, Windows, Linux` <sub>(⭐ 17 · updated 2026-04)</sub>
- [BaldavengerPlugins](https://github.com/baldavenger/BaldavengerPlugins) - OpenFX image-processing and grading plugins. *(by baldavenger)* `Free` `macOS, Windows, Linux` `Open source (GPL-3.0)` <sub>(⭐ 148 · updated 2021-09)</sub>
- [boilify](https://github.com/Microck/boilify) - Line-boil OpenFX effect for hand-drawn jitter. Resolve Studio 20+. *(by Microck)* `Free` `macOS, Windows, Linux` `20+` `Open source (MIT)` <sub>(⭐ 12 · updated 2026-07)</sub>
- [Boris FX (Continuum, Sapphire, SynthEyes)](https://borisfx.com/products/continuum) - Industry standard suite for VFX, color, and effects. Also by the same developer: [Boris FX SynthEyes](https://borisfx.com/products/syntheyes/) (camera tracking with Fusion and Resolve export). *(by Boris FX)* `Paid`
- [CineMatch](https://www.cinematch.com) - Camera matching plugin made by FilmConvert. *(by FilmConvert)* `Paid`
- [Colourlab.ai (Look Designer)](https://www.colourlab.ai) - Look creators, grain, and AI grading. Used for color correction and film emulation. `Paid`
- [CorridorKey-Runtime](https://github.com/alexandremendoncaalvaro/CorridorKey-Runtime) - Native AI keying runtime and OFX plugin for DaVinci Resolve. Built in collaboration with Corridor Digital; supports Windows (NVIDIA RTX) and macOS (Apple Silicon). *(by Alexandre Alvaro)* `Free` `macOS, Windows` `20` <sub>(⭐ 790 · updated 2026-08)</sub>
- [davinci-shortform-overlays](https://github.com/Creative-Crafter/davinci-shortform-overlays) - Fusion generator with switchable TikTok, Shorts, and Reels safe-zone overlays; distributed as a .drfx template. *(by Creative-Crafter)* `Free` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 14 · updated 2026-10)</sub>
- [Dec18 Plugin Manager](https://github.com/Dec18studios/Dec18-Plugin-Manager) - Plugin download/update manager with hash checks and backups; individual plugins have separate licenses. *(by Dec18studios)* `Free/Paid` `macOS, Windows, Linux` <sub>(⭐ 9 · updated 2026-11)</sub>
- [Dehancer Pro](https://www.dehancer.com) - Specialized grain and film emulation. `Paid`
- [Digital Anarchy (Beauty Box)](http://www.digitalanarchy.com/beautyVID/main.html) - Beauty and deflicker effects. Beautybox is highly recommended. *(by Digital Anarchy)* `Paid`
- [DMC-BaldavengerOFX (macOS arm64)](https://github.com/Demystify-Color/DMC-BaldavengerOFX-MacOSarm64) - Baldavenger OpenFX collection rebuilt as macOS universal binaries. *(by Demystify-Color)* `Free` `macOS` `Open source (GPL-3.0)` <sub>(⭐ 13 · updated 2026-05)</sub>
- [Faceworld Video plugins](https://faceworld.video) - OFX plugins, each with After Effects and Premiere versions in the same purchase: [GLAZE CRT](https://faceworld.video/product/glaze) (CRT, VHS and analog looks, $84); [FilmOut](https://faceworld.video/product/filmout) (film emulation with grain and halation, $89); [Screen Studio](https://faceworld.video/product/screen-studio) (footage filmed off a screen, $69). *(by Faceworld Video)* `Paid` `macOS, Windows`
- [Film Convert (Nitrate)](http://www.filmconvert.com) - Film emulation and grain. `Paid`
- [Filmworkz](https://filmworkz.com) - Restoration tools from Digital Vision. *(by Digital Vision)* `Paid`
- [framechart](https://framechart.com) - OFX plugin that generates animated charts (line, bar, race charts, and more) from .csv data files. *(by DonData)* `Paid`
- [FuAlign](https://github.com/brunocbreis/FuAlign) - Align and distribute visual elements in Fusion compositions. *(by brunocbreis)* `Free` `macOS, Windows` <sub>(⭐ 35 · updated 2022-08)</sub>
- [Gaussian Splatting for DaVinci Resolve](https://aescripts.com/gaussian-splatting-for-davinci-resolve) - Import, manipulate, and GPU-render Gaussian-splat PLY scenes, including depth output. Resolve 18-21. *(by aescripts)* `Paid` `18-21` <sub>(updated 2026-02)</sub>
- [Greyscale Labs (Nano, Serum, Scalar)](https://greyscalelabs.com/nano) - Nano (Diffusion), Serum (Skin Refinement), and Scalar (Color-Control/uprez/debanding). *(by Greyscale Labs)* `Paid`
- [gyroflow-plugins](https://github.com/gyroflow/gyroflow-plugins) - Gyro-data-driven stabilization via OpenFX and other plugin formats (the OFX plugin form of Gyroflow). *(by gyroflow)* `Free` `macOS, Windows, Linux` `Open source (GPL-3.0)` <sub>(⭐ 153 · updated 2026-11)</sub>
- [Hazy digital diffusion](https://www.filmconvert.com/plugin/hazy) - Diffusion plugin. `Paid`
- [Invizipro film grain](https://www.invizipro.com) - Film grain tool. `Paid`
- [Kromatika DigiDiff diffusion](https://www.kromatica.co/pages/digidiff) - Diffusion plugin. `Paid`
- [Lens Imitation OFX](https://albaitasvir.com/programs/lens-imitation) - Anamorphic lens look on one node: squeeze, oval bokeh, flares, grain. *(by Bai Khairullin (Әl-Bai Tasvir))* `Paid` `macOS, Windows` `18+`
- [lenscorrect-ofx](https://github.com/murtazatunio/lenscorrect-ofx) - Lensfun/DNG-based lens distortion, vignetting, and lateral chromatic-aberration correction OpenFX. *(by murtazatunio)* `Free` `macOS` `Open source (MIT)` <sub>(⭐ 11 · updated 2026-07)</sub>
- [Livegrain](http://www.live-grain.com) - High-end film grain. Noted as expensive, but used in Hollywood. `Paid`
- [Maxon (Red Giant Universe)](https://www.redgiant.com/universe) - VFX and effects suite. *(by Maxon)* `Paid`
- [Neat Video NR](http://www.neatvideo.com/overview.html) - Industry standard video noise reduction. `Paid`
- [NewBlue](https://www.newbluefx.com) - Mostly for titling, but some other tools. Common for AVID systems. `Paid`
- **NodeMill LensNode** - Lens Simulations. `Paid`
- [NTSC-RS](https://ntsc.rs) - Provides a VHS Effect in OpenFX. `Paid` <sub>(⭐ 2552 · updated 2026-09)</sub>
- [OpenEmulsion](https://github.com/technomancer702/openemulsion) - Open-source film-emulation OFX: negative and print response, grain, halation. *(by technomancer702)* `Free` `Windows` `Open source (MPL-2.0)` <sub>(⭐ 6 · updated 2026-10)</sub>
- [purzos-ofx](https://github.com/purzbeats/purzos-ofx) - Purzos collection of retro, analog, glitch, CRT, and VHS OpenFX effects. MIT. *(by purzbeats)* `Free` `macOS, Windows, Linux` <sub>(⭐ 37 · updated 2026-07)</sub>
- [QR-coder](https://github.com/nikita-petrovich/OFX-QRCoder) - Generate QR codes right in DaVinci Resolve or other OpenFX compatible software. *(by nikita-petrovich)* `Free` `macOS` `Open source (MIT)` <sub>(⭐ 7 · updated 2025-07)</sub>
- [RE:vision Effects](https://revisionfx.com/products/for/resolve) - Includes Twixtor (for speed warps) and ReelSmart Motion Blur. `Paid`
- [Resolve Telemetry Overlay](https://ligh-t-ouch.com/resolve-telemetry-overlay) - Garmin and COROS FIT data as overlays inside Resolve. *(by Light-Touch)* `Paid` `macOS, Windows`
- [RetouchForMe](https://retouch4.me/videoretouching) - Beauty effects. `Paid`
- [Reverator film emulation](https://www.reverator.com) - Film emulation tool. `Paid`
- [Shaderfuse](https://github.com/nmbr73/Shaderfuse) - Shadertoy-style GPU shaders converted into Fusion Fuses. *(by nmbr73)* `Free` `macOS, Windows` <sub>(⭐ 80 · updated 2026-11)</sub>
- [Simple LUT Generator](https://github.com/Lo1s-pgn/Simple-LUT-Generator) - LUT generator that runs in the Color page of DaVinci Resolve. Automatically adapts to the resolution of your source to generate the largest grid possible. Useful for DITs or colorists exporting an in-camera LUT on set. *(by Loïs Plagnard)* `Free` `macOS, Windows, Linux` `Open source (GPL-3.0)` <sub>(⭐ 6 · updated 2026-10)</sub>
- [spektrafilm OFX](https://spektrafilm.114c.de) - Beta spectral film-emulation OFX with negative, print, and scan stages. Install requires Resolve Studio. *(by spektrafilm)* `Free` `macOS, Windows, Linux` `Studio` <sub>(updated 2026-09)</sub>
- [Tangenten](https://tangenten.gumroad.com) - Motion graphics and character animation tools: Puppet Pin, physics simulation, generative fill, and more. *(by Tangenten)* `Paid` `macOS, Windows, Linux`
- [Tetrahedral Interpolation for Fusion](https://github.com/EmberLightVFX/Tetrahedral-Interpolation-for-Fusion) - Fusion implementation of tetrahedral color manipulation. *(by EmberLightVFX)* `Free` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 32 · updated 2021-04)</sub>
- [Textuler](https://textuler.io/features) - Ultimate plugin for creating chat & text bubbles, advanced text, and UI elements. `Paid`
- **TimeInPixel (Nobe tools)** - Color Assistance Tools: Nobe OmniScope, Nobe Display, False Color Nobe. `Paid`
- [Totonoe Skin Retouch](https://totonoe.designstudiomarimo.com/en/resolve) - Skin-smoothing OFX for Mac, tested on Free 20.3.2. *(by Totonoe)* `Paid` `macOS` `20.3.2`
- [VideoVillage (Filmbox/Scatter)](https://videovillage.co/filmbox) - FilmBox (Film Emulation) and Scatter (Diffusion). Also makes Lattice (LUT builder). *(by VideoVillage)* `Paid` `macOS only`

## Templates, Macros, & Scripts

*Ready-made templates, Fusion macros, scripts, and preset packs.*

- [Aerialgrade D-Log LUT Pack](https://aerialgrade.bardach-technologies.com/luts) - DJI D-Log to Rec.709 conversion plus 8 looks. *(by Bardach Technologies)* `Paid` `macOS, Windows, Linux`
- [AEScripts (BeatEdit / ShotList Creator)](https://aescripts.com) - Offers scripts like BeatEdit for rhythm and ShotList Creator. *(by AEScripts)* `Paid`
- **Art3studios** - Offers "some nice free preset things with titles". `Free/Paid`
- [Chris Boustedt](https://www.chrisboustedt.com/products/chriss-boustedts-edit-like-tom-noske-asset-pack) - Clean preset packs for simple animations (e.g., The Minimal Preset Pack). *(by Chris Boustedt)* `Paid`
- [DigDeScript text effects](https://www.patreon.com/digdescript) - Free Fusion text effects: [ExplodingTextV1](https://www.patreon.com/digdescript/posts/explodingtextv1-173018302) (per-character text explosion title); [Text+ Motion Animator](https://www.patreon.com/digdescript/posts/text-motion-free-173100227) (Text+ entrances and exits without keyframes). *(by DigDeScript)* `Free` `Windows, Linux` `21+`
- **DrFusion MotionCurves PRO Script** - Script/macro tool. *(by DrFusion)* `Paid`
- [Editors Lab](https://editorslab.store) - Creative hub for presets and plugins (e.g., AuthenticVHS, Motion Sweet). `Paid`
- [EditorScripts](https://github.com/oliwiergesla/editorscripts) - A free, open-source toolkit of Lua scripts for DaVinci Resolve Studio 20+ that streamline workflows for editors and colourists. *(by Oliwier Gesla)* `Free` `macOS, Windows` `Resolve Studio 20+` `Open source (GPL-3.0)` <sub>(⭐ 2 · updated 2026-11)</sub>
- [Essentials Preset Pack](https://gregeditsvideo.com) - 21 DaVinci Resolve presets for saving time editing. *(by Greg Edits Video)* `Paid` `macOS, Windows, Linux` `18.5`
- [European Filmmaker (Asset Blaster)](https://www.europeanfilmmaker.com) - Asset Blaster transforms assets, animates titles, and adds visual effects. *(by European Filmmaker)* `Paid`
- **Jayaretv** - Templates & Tools provider. `Paid`
- [Krispy Tools](https://github.com/ENDO1996/krispy-tools) - 17 Lua scripts for Studio: SRT to animated captions, version-diff markers, batch export, YouTube chapters. *(by Kristaps Prūsis)* `Free` `macOS, Windows` `Studio 19.1+` `Open source (MIT)` <sub>(⭐ 2 · updated 2026-11)</sub>
- [Map Animation Toolkit](https://motionepic.gumroad.com/l/ipxyrl) - Map animations in Resolve. *(by MotionEpicFX)* `Paid` `macOS, Windows, Linux` `21.2`
- [Map Engine](https://davincikit.com/product/map-engine) - Lua Map Animation script for Fusion; similar to GeoLayers. Supports Geo Shapes through GeoJSONs, custom Map Styles, OpenStreetMap-powered location search and map routing and more. *(by Kai Engels)* `Paid` `macOS, Windows` `18.6+`
- [Marker Madness Suite](https://resolve-tools.com) - Marker utility: browse, filter, batch rename, recolor, nudge, promote, and copy markers across timelines and projects. Exports CSV shot lists with thumbnails, generates shot-change reports, and exchanges markers with Premiere Pro and Avid Media Composer. *(by resolve-tools)* `Free` `macOS, Windows, Linux` `21+`
- [Meta Fide](https://www.metafide.com) - Various scripts and Fusion tools, including project setup and ASCII converters. `Paid`
- **Motion VFX** - High-quality, native Resolve templates and packs (e.g., McamRig). `Paid`
- [MrAlexTech (Magic Suite)](https://www.mralextech.com) - Creator offering tools like MagicAnimate, Magic Subtitle, and MagicZoomPro. *(by MrAlexTech)* `Paid`
- [MrJustinEdits](https://mrjustinedits.com/en-gbp) - Offers effects like Paper Animator Pro v2 and Easy Camera Shake. *(by MrJustinEdits)* `Paid`
- [MultiFrame for DaVinci Resolve](https://iamkoltunov.gumroad.com/l/multiframe-for-davinci-resolve) - Lua/Fusion script that turns 2-50 selected Media Pool items into editable multi-image layouts (grids, stacked, hero, focus, editorial, and more). Generates an editable Fusion node graph with layout and animation controls in the Edit page Inspector. Free edition supported; free Trial covers 2-3 items. *(by iamkoltunov)* `Free/Paid` `macOS, Windows` `21+ (Free or Studio)`
- [NeoEditFX](https://neoeditfx.com) - Plugin and preset packs for the Edit page: keyframe-free text animation and titles, stylized caption presets, effects plugins, motion tools (zoom, shake, facecam), and an animated text highlighter. Works in Free and Studio. Includes a free Starter Pack. *(by Victor Grubbe)* `Free/Paid` `macOS, Windows` `20+`
- [Orson Lord (Snap Captions)](https://orsonlord.com) - Captions with animations and templates. *(by Orson Lord)* `Paid`
- [PeeJ](https://peejent-shop.fourthwall.com/en-gbp) - Full of Tools, Title Packs, Macros etc. `Paid`
- [Puppet Pin Tool](https://tangenten.gumroad.com/l/PuppetPinTool) - This is a fuse script i made for the davinci fusion page that mimics the 'puppet pin' effect found in adobe after effects and other programs. Also works as a rigging and animation tool for 2d characters using inverse and forward kinematic joints. Great for animating images in a natural way without awkward distortions. *(by Tangenten (https://tangenten.gumroad.com/))* `Paid` `macOS, Windows, Linux` `20+ (Free or Studio)`
- **Ryan Osborne** - Creator found on buymeacoffee. `Paid`
- [Safe Zone Overlays](https://tanglement.ai/safe-zone-guides) - PNG safe-zone guides for TikTok, Reels, Shorts and Stories. *(by Tanglement)* `Paid` `macOS, Windows, Linux`
- [sh4rk plugins and macro packs](https://sh4rkk.com) - Fusion macros and Edit page effects that run in free Resolve and Studio: [Audio Visualiser Plugin](https://sh4rkk.com/visualiser-plugin) (animates anything to audio; free edition, full $32.90); [sh4rk's Editing Pack 2](https://sh4rkk.com/editing-pack-2) (macros, overlays, textures and sound effects; free edition, full $32.90); [QuickCam](https://sh4rkk.com/quickcam) (3D camera moves without keyframes; free edition, Pro $26.90); [Text Styles](https://sh4rkk.com/text-styles) (animated type from scanned media; free edition, full $22.90); [sh4rk's 3D Text Animator](https://sh4rkk.com/3d-text-animator) (letter by letter 3D text; free edition, Pro $18.90); [Blurify](https://sh4rkk.com/blurify) (render-time motion blur, $9.90); [Procedural VHS](https://sh4rkk.com/procedural-vhs) (tape damage from your footage, $12.90); [Procedural CRT](https://sh4rkk.com/procedural-crt) (subpixel CRT look, $9.90); [Text Message Bubbles](https://sh4rkk.com/text-message-bubbles) (iMessage-style threads, free); [ShallowGlow](https://sh4rkk.com/?product=shallow-glow) (light-like glow, free). *(by sh4rk)* `Free/Paid` `macOS, Windows, Linux` `19.1+`
- [StirlingSupplyCo](https://stirlingsupply.co/en-gbp/collections/plugins-and-presets) - Repository of Tools and effects, including EASY Locked-On Stabilization and Master Tracker. `Paid`
- [Sualvi](https://store.sualvi.com) - Various Micro Tools and Effects. `Paid`
- [TheResolve.Store](https://theresolve.store/#) - Offers asset packs including RESOLVEX Transitions and KINETICX Titles. `Paid`
- **VideoHive/Envato Market** - Extensive collection of macros, editable titles, and plugins for common trendy effects. `Paid`
- [WeSuckLess Reactor 3 for Fusion](https://www.steakunderwater.com/wesuckless/viewforum.php?f=32) - Package manager for Fusion tools and macros. Free to install, suggested donation for some tools. `Free/Donation`
- [X-Session](https://www.xsession.shop/home) - Pro-Grade Presets (e.g., Auto SFX, Motion Sweet). `Paid`

## Workflow & Integration Tools

*Encoder plugins, MAM/PAM integrations, MCP servers, stabilization, and utility tools.*

- [AfterEffects to DaVinci Resolve](https://github.com/IgorRidanovic/AfterEffects_to_DaVinci_Resolve) - Brings After Effects renders into Resolve workflows. Also by the same developer: [DaVinciResolve-ClipLister](https://github.com/IgorRidanovic/DaVinciResolve-ClipLister) (exports bin clip metadata as CSV or HTML); [DaVinciResolve-DynamicText](https://github.com/IgorRidanovic/DaVinciResolve-DynamicText) (dynamic title text scripting). *(by IgorRidanovic)* `Free` `Windows` `Open source (MIT)` <sub>(⭐ 41 · updated 2019-04)</sub>
- [ARISDA Bridge](https://arisdabridge.com) - Companion app for Resolve Studio that fixes the Edit-page timecode freeze during playback (Scripting API + MIDI) and adds frame-accurate LTC timecode on the Fairlight page. Includes automatic per-project work-time tracking with multilingual PDF invoicing and a standalone Studio Clock. No extra hardware required. *(by ARISDA)* `Paid` `Windows` `Studio 21 (Windows 11)`
- [Assetszy](https://github.com/islamifty/assetszy-release) - Enterprise workflow plugin: search, preview, and import premium stock videos, photos, transparent vectors, audio, SFX, and YouTube downloads directly into the media pool and timeline. Also includes auto-transcription and styled subtitles. *(by Iftekharul Islam)* `Free` `macOS, Windows` `Studio (19 to 21+)` <sub>(⭐ 3 · updated 2026-06)</sub>
- [Audio Visualiser Converter](https://sh4rkk.com/visualiser-converter) - Turns audio into the spectrogram that the sh4rk Audio Visualiser Plugin reads; web, Windows and Python versions. *(by sh4rk)* `Free` `macOS, Windows, Linux`
- [Auto Import](https://github.com/ChristyKail/resolve_auto_import) - This tool is mainly designed for DIT and dailies work, where you need to quickly import the contents of a camera card (or multiple camera cards) into a DaVinci Resolve bin, and create a timeline of all clips per camera card. This tool allows you to select any number of camera rolls at the Finder level, and quickly import them into Resolve using a Finder QuickAction. *(by Christy Kail)* `Free` `macOS` `Tested with 19.0.3 and later` <sub>(⭐ 12 · updated 2026-06)</sub>
- [Blender to Resolve Bridge](https://superhivemarket.com/products/blender-to-resolve-bridge) - Blender render handoff with bins, timeline settings, and color transforms. Windows 10/11, Blender 4.2+, Resolve 19. *(by superhive)* `Paid` `Windows` `19`
- **BMD's x264 Encoder** - Provided uncompiled by default; requires manual compilation. *(by BMD)* `Free` `Studio Required`
- [Cheetah Video Proxy Generator](https://fractale.itch.io/cheetah-video-proxy-generator) - Creates H.264/H.265, DNxHR, and ProRes proxies for Resolve, including portrait-aware sizing. macOS needs separate FFmpeg. *(by Fractale)* `Free` `macOS, Windows` <sub>(updated 2024)</sub>
- [ChopChop](https://www.chopchopsystems.com) - Tool to sync, organize footage, and build sync maps in 60 seconds. `Paid`
- [ClipDock](https://github.com/Srcanesen/ClipDock) - Studio panel that searches and downloads YouTube, Pexels, Pinterest and Instagram clips into the Media Pool. *(by Srcanesen)* `Free` `macOS` `Studio` `Open source (MIT)` <sub>(⭐ 2 · updated 2026-11)</sub>
- [Creative Handoff Kit](https://silentstorm290.github.io/queststudio-creative-handoff-kit) - Markdown and CSV planning templates for video projects. *(by QuestStudio team)* `Free`
- [cutmaster-ai](https://github.com/CelaviiHQ/cutmaster-ai) - MCP toolkit and Resolve workflow panel. The public toolkit is separate from the paid CutMaster Studio macOS app. *(by CelaviiHQ)* `Free/Paid` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 3 · updated 2026-07)</sub>
- [CutMatch](https://cutpointlabs.com/cutmatch) - Standalone macOS app for trailer, marketing, and conform editors who need to rebuild source-based conforms from finished reference videos. Visually matches a reference export to source media and exports a conform-ready CMX3600 EDL. Also by the same developer: [Render Queue Monitor](https://cutpointlabs.com/render-queue-monitor/) (free; watch and control Resolve Studio renders from any browser on the local network). *(by Cutpoint Labs LLC)* `Free/Paid` `macOS` `No specific Resolve version required`
- [DaVinci Resolve DRP Font Auditor & Mapper](https://github.com/mrchrisster/davinci-font-auditor) - Desktop utility to audit, scan, and map font family usage across timelines directly from a DaVinci Resolve project (.drp) file, completely offline, without opening Resolve. *(by Mrchrisster)* `Free` `macOS, Windows, Linux` `Tested on 20` <sub>(⭐ 0 · updated 2026-05)</sub>
- [davinci-mcp-professional](https://github.com/hoyt-harness/davinci-mcp-professional) - MCP automation organized around Resolve workflows/domains. 'Professional' is the project name, not a paid license. *(by hoyt-harness)* `Free` `macOS, Windows, Linux` `Open source (GPL-3.0)` <sub>(⭐ 26 · updated 2026-11)</sub>
- [davinci-resolve-cli](https://github.com/Poechant/davinci-resolve-cli) - Command-line control of Resolve projects, media, timelines, and rendering. Resolve 18+; Studio recommended. *(by Poechant)* `Free` `macOS, Windows, Linux` `18+` `Open source (MIT)` <sub>(⭐ 55 · updated 2026-05)</sub>
- [davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) - AI-client access to media, timeline, rendering, and other Resolve operations through MCP. Studio workflow. *(by samuelgursky)* `Free` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 4477 · updated 2026-11)</sub>
- [davinci-resolve-mcp (apvlv)](https://github.com/apvlv/davinci-resolve-mcp) - Another Resolve/Fusion MCP implementation; capabilities differ from the other servers. *(by apvlv)* `Free` `Open source (MIT)` <sub>(⭐ 81 · updated 2026-10)</sub>
- [DaVinci-Resolve-Scripts](https://github.com/X-Raym/DaVinci-Resolve-Scripts) - Free scripts for editing, markers, properties, and project workflows. *(by X-Raym)* `Free` `macOS, Windows, Linux` <sub>(⭐ 102 · updated 2025-10)</sub>
- [DaVinci-Resolve-Utilities](https://github.com/jjsawdon/DaVinci-Resolve-Utilities) - Proxy/cache utilities, YouTube chapter export, and project-template helpers. *(by jjsawdon)* `Free` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 44 · updated 2025-02)</sub>
- [DaVinciResolve-metadata](https://github.com/deric/DaVinciResolve-metadata) - Synchronize camera EXIF metadata into the Resolve Media Pool using ExifTool. *(by deric)* `Free` `macOS, Windows, Linux` `Open source (Apache 2.0)` <sub>(⭐ 72 · updated 2025-10)</sub>
- [DaVinciResolveScript](https://github.com/fukco/DaVinciResolveScript) - Metadata and workflow scripting tools. *(by fukco)* `Free` `macOS, Windows` `Open source (MIT)` <sub>(⭐ 57 · updated 2026-04)</sub>
- [DVR Timeline Version Manager](https://github.com/wotography/DVR-timeline-version-manager) - A script that increments timeline versions with dates. *(by wotography)* `Free` `macOS, Windows, Linux` `Open source (GPL-3.0)` <sub>(⭐ 9 · updated 2026-07)</sub>
- [EditShare Flow Panel](https://editshare.com/editshares-flow-panel-for-davinci-resolve-studio-creates-gateway-to-wider-media-ecosystem-and-remote-proxy-editing) - Workflow Integration for Media Asset Management (MAM) in enterprise environments. *(by EditShare)* `Paid` `Studio Required`
- [ffmpeg_encoder_plugin](https://github.com/EdvinNilsson/ffmpeg_encoder_plugin) - FFmpeg-powered export/encoding plugin for Resolve Studio. *(by EdvinNilsson)* `Free` `macOS, Windows, Linux` `Studio` `Open source (GPL-3.0)` <sub>(⭐ 279 · updated 2026-11)</sub>
- [ffmpeg-extract-clips-davinci-resolve-edl](https://github.com/ctsrc/ffmpeg-extract-clips-davinci-resolve-edl) - Rust/FFmpeg utility that extracts source clip ranges from a Resolve EDL. *(by ctsrc)* `Free` `Open source (ISC)` <sub>(⭐ 16 · updated 2024-12)</sub>
- [Font Scanner and Installer for DaVinci Resolve](https://github.com/MansiVisuals/Font-Scanner-and-Installer-for-DaVinci-Resolve) - Locate/install fonts for Resolve workflows. Fully tested on macOS; basic Windows/Linux support. *(by MansiVisuals)* `Free` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 6 · updated 2025-05)</sub>
- [footbrake](https://github.com/veryqiang/footbrake) - GUI for media/timeline automation, rendering, transcoding, and XML/AAF workflows. Archived; legacy macOS/Resolve 16. *(by veryqiang)* `Free` `macOS` `Open source (GPL-3.0)` <sub>(⭐ 13 · updated 2020-03)</sub>
- [GyroFlow](https://gyroflow.xyz) - Reads camera gyro data to stabilize footage. Free and open source. `Free` <sub>(⭐ 122 · updated 2026-09-01)</sub>
- [Main Concept](https://www.mainconcept.com/blackmagic-plugins) - Encoder plugin for specialized deliverables (e.g., AS-11 UK DPP) and 8K HEVC. `Paid` `Studio Required`
- [multicam-logger](https://github.com/FranzWegner/multicam-logger) - Logs camera switching into edit lists for post-production workflows. *(by FranzWegner)* `Free` <sub>(⭐ 39 · updated 2022-12)</sub>
- [otio-kit](https://github.com/Egnatia-OC/otio-kit) - Compiles a YAML brief into an OTIO timeline Resolve imports, no scripting needed. *(by Egnatia OC (independent))* `Free` `macOS, Windows, Linux` `18.6+` `Open source (AGPL-3.0)` <sub>(⭐ 1 · updated 2026-11)</sub>
- [PostFlows script suite](https://postflows.github.io) - Directory of free MIT-licensed Resolve Studio scripts for text/fonts, markers, media bins, timelines, batch rename, VFX markers, title management, conform, and more (Studio 20+). Individual tool repos are consolidated here. *(by postflows)* `Free` `macOS, Windows` `Studio 20+` <sub>(updated 2026)</sub>
- [Project Architect](https://focol.io) - Sorts the Media Pool into bins from clip metadata (camera, shoot day, duplicates). Needs Studio. In beta and not for sale yet. *(by Focol.io)* `macOS, Windows` `Studio 21`
- [proxima](https://github.com/in03/proxima) - Queues, distributes, encodes, and automatically links proxy media across workers. *(by in03)* `Free` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 75 · updated 2026-11)</sub>
- [RefreshResolveMedia](https://github.com/horshack-dpreview/RefreshResolveMedia) - Force Resolve to refresh stale media after files are edited outside Resolve. *(by horshack-dpreview)* `Free` `macOS, Windows` `Open source (GPL-3.0)` <sub>(⭐ 14 · updated 2025-01)</sub>
- [resolve-advanced-importer](https://github.com/heyJordanParker/resolve-advanced-importer) - Watch a folder and import new media into a selected Resolve bin. *(by heyJordanParker)* `Free` `Open source (MIT)` <sub>(⭐ 16 · updated 2022-01)</sub>
- [resolve-bulk-exporter](https://github.com/austinwitherspoon/resolve-bulk-exporter) - Queue multiple timelines for bulk export using the Resolve Python API. *(by austinwitherspoon)* `Free` `Windows` `Open source (GPL-3.0)` <sub>(⭐ 12 · updated 2021-02)</sub>
- [resolve-claude-mcp](https://github.com/barckley75/resolve-claude-mcp) - Claude/MCP integration for Resolve automation. Tested on Apple Silicon; transcription and screenshots are macOS-only. *(by barckley75)* `Free` `macOS` `Open source (MIT)` <sub>(⭐ 404 · updated 2026-05)</sub>
- [resolve-otio](https://github.com/eric-with-a-c/resolve-otio) - OpenTimelineIO interoperability with Resolve. *(by eric-with-a-c)* `Free` `macOS, Windows, Linux` `Open source (Apache 2.0)` <sub>(⭐ 27 · updated 2022-01)</sub>
- [resolve-scripts](https://github.com/thatcherfreeman/resolve-scripts) - Everyday Resolve/Fusion automation: timeline, metadata, render, relinking, and other helpers. *(by thatcherfreeman)* `Free` `macOS, Windows, Linux` <sub>(⭐ 18 · updated 2026-11)</sub>
- [ResolveOFX_NDIOutput](https://github.com/lightsailvr/ResolveOFX_NDIOutput) - NDI HDR network-video output through OpenFX. Resolve 17+; building from source requires the NDI Advanced SDK. *(by lightsailvr)* `Free` `macOS, Windows` `17+` `Open source (GPL-3.0)` <sub>(⭐ 11 · updated 2026-11)</sub>
- [Shutter Encoder](https://www.shutterencoder.com) - Standalone FFmpeg-based media prep and delivery companion: DNxHR/ProRes conversion, rewrap, subtitles, cut detection, EDL export, QC. Not a Resolve plugin. *(by Paul Pacifico)* `Free` `macOS, Windows, Linux`
- [Studio Network Solutions (ShareBrowser)](https://www.studionetworksolutions.com/sns-unveils-sharebrowser-workflow-integration-plugin-for-davinci-resolve) - ShareBrowser MAM workflow integration plugin. `Paid` `Studio Required`
- [SynCut](https://syncut.io) - Finds commercially-licensed music whose beats land on the cuts you already made. Reads your open Resolve timeline, detects cuts and tempo, and scores a licensed catalog to surface tracks that fit the edit. Mac now; Premiere Pro in beta. `Free/Paid` `macOS` `18 or later`
- [Toolbox](https://github.com/VilleOlof/Toolbox) - Various Utilities for Common Tasks. *(by u/VilleOlof)* `Free` `Open source (MIT)` <sub>(⭐ 59 · updated 2024-09)</sub>
- [unofficial-davinci-mcp](https://github.com/wassermanproductions/unofficial-davinci-mcp) - MCP integration with live Studio control and a Free-edition interchange workflow using FCPXML/LUTs. Studio 21 verified upstream. *(by wassermanproductions)* `Free` `macOS, Linux` `Open source (Apache 2.0)` <sub>(⭐ 38 · updated 2026-07)</sub>
- [Useful.Resolve](https://github.com/ambustion/Useful.Resolve) - Colorist workflow helpers including gallery still capture at markers. Legacy Python 3.6-era setup. *(by ambustion)* `Free` `Open source (GPL-3.0)` <sub>(⭐ 23 · updated 2022-01)</sub>
- [videoflo](https://github.com/tonyflo/videoflo) - Python helpers for organizing and automating YouTube video production in Resolve. *(by tonyflo)* `Free` <sub>(⭐ 96 · updated 2026-10)</sub>
- [Voukoder](https://www.voukoder.org) - Encoder plugin. Codecs may not be licensed for commercial use. `Free/Paid` `Windows-only` `Studio Required`
- [VSE OTIO Export](https://github.com/tin2tin/VSE_OTIO_Export) - Blender Video Sequence Editor timeline export through OpenTimelineIO. *(by tin2tin)* `Free` `Windows` <sub>(⭐ 32 · updated 2023-11)</sub>

## Subtitles & Captions

*Transcription, subtitle, caption, and dialogue-cleanup tools (AI and otherwise).*

- [auto-editor](https://github.com/WyattBlue/auto-editor) - Standalone automatic editing with NLE timeline-export workflows; not a native Resolve plugin. *(by WyattBlue)* `Free` `Open source (Unlicense)` <sub>(⭐ 6202 · updated 2026-11)</sub>
- [auto-silence-cut](https://github.com/YourAverageMo/auto-silence-cut) - Automatic silence cutting with an editable Resolve workflow. *(by YourAverageMo)* `Free` `macOS, Windows` `Open source (MIT)` <sub>(⭐ 25 · updated 2025-09)</sub>
- [auto-subs](https://github.com/tmoroney/auto-subs) - Local transcription and styled/animated subtitle workflows, with standalone and Resolve integration. *(by tmoroney)* `Free` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 4628 · updated 2026-11)</sub>
- [automarker-clay](https://github.com/acrilique/automarker-clay) - Music-tempo beat detection and timeline markers for Resolve, Premiere Pro, and After Effects. Successor to AutoMarker. *(by acrilique)* `Free` `macOS, Windows, Linux` `Open source (GPL-3.0)` <sub>(⭐ 12 · updated 2025-12)</sub>
- [autotitles-community](https://github.com/ikm-san/autotitles-community) - CLI/API subtitle-to-Fusion-title workflow for Studio. Free for commercial video work, but not open source. *(by ikm-san)* `Free/Paid` <sub>(⭐ 0 · updated 2026-07)</sub>
- [Bigger Subs](https://thebiggerstudio.com/subs) - Desktop app that transcribes the timeline locally and lays down word-by-word animated captions. *(by The Bigger Studio)* `Paid` `macOS, Windows` `21+`
- [clautter](https://github.com/Nusscookie/clautter) - AI-assisted talking-head cleanup. Beta; plugin is free (paid installer planned). *(by Nusscookie)* `Free` `macOS, Windows, Linux` `Open source (GPL-3.0)` <sub>(⭐ 4 · updated 2026-06)</sub>
- [DaVinci Sub Translator / Sub Tool / TTS (Ko-fi)](https://ko-fi.com/s/706feb3730) - A creator's Ko-fi suite of subtitle tools: subtitle editing/search-replace, online/LLM translation of subtitle tracks, and text-to-speech from timeline text or subtitles (Microsoft/MiniMax/OpenAI voices). External provider costs may apply. *(by Ko-fi creator)* `Free/Paid`
- [DaVinci-Gate](https://github.com/randyrektor/DaVinci-Gate) - Analyze per-speaker podcast silence and rebuild gated audio tracks after preview. Requires Resolve 20+ and FFmpeg. *(by randyrektor)* `Free` `macOS, Windows, Linux` `20+` <sub>(⭐ 10 · updated 2026-07)</sub>
- [DaVinci-Resolve-Whisper](https://github.com/2445868686/DaVinci-Resolve-Whisper) - Whisper transcription through local or cloud-backed workflows. Also by the same developer: [DaVinci-Resolve-TTS](https://github.com/2445868686/DaVinci-Resolve-TTS) (text to speech through outside voice services, which can cost money). *(by 2445868686)* `Free` `macOS, Windows` <sub>(⭐ 13 · updated 2025-09)</sub>
- [fast-autocut](https://github.com/abhirup780/fast-autocut) - Silence removal that builds a new timeline while retaining externally recorded audio sync. Windows, Resolve Studio 18.5+, Python, FFmpeg. *(by abhirup780)* `Free` `Windows` `Studio 18.5+` `Open source (MIT)` <sub>(⭐ 3 · updated 2026-07)</sub>
- [HushCut](https://github.com/oliwoli/HushCut) - Silence-based editing helper for Resolve workflows. *(by oliwoli)* `Free` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 21 · updated 2026-11)</sub>
- [Resolve-OpenCaptions](https://github.com/david-ca6/Resolve-OpenCaptions) - Converts subtitles into editable Text+ clips; supports Free and Studio. *(by david-ca6)* `Free` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 45 · updated 2026-08)</sub>
- [resolve-text-index](https://github.com/postflows/resolve-text-index) - Search, edit, and CSV round-trip Text+, MultiText, and subtitle text. Studio 20+; optional LanguageTool spell-check. *(by postflows)* `Free` `macOS, Windows` `Studio 20+` `Open source (MIT)` <sub>(⭐ 0 · updated 2026-03)</sub>
- [resolve-textplus-srt-importer](https://github.com/JiginJayaprakash/resolve-textplus-srt-importer) - Imports SRT subtitles as styled Fusion Text+ clips. *(by JiginJayaprakash)* `Free` <sub>(⭐ 2 · updated 2026-03)</sub>
- [snap-captions](https://github.com/cutbypham/snap-captions) - Community Snap Captions distribution and additional caption styles. *(by cutbypham)* `Free` `Open source (Unlicense)` <sub>(⭐ 28 · updated 2025-03)</sub>
- [squawk](https://github.com/in03/squawk) - Whisper subtitle integration that renders timeline audio, transcribes it, and imports subtitles. Resolve 18; archived / no longer maintained. *(by in03)* `Free` `18` `Open source (MIT)` <sub>(⭐ 40 · updated 2024-11)</sub>
- [srt_to_textplus](https://github.com/atmosfar/srt_to_textplus) - Generate animated Fusion TextPlus titles from SRT subtitles. Legacy Python 2.7 workflow. *(by atmosfar)* `Free` <sub>(⭐ 13 · updated 2020-09)</sub>
- [whisper-word-captions](https://github.com/philippprimisser-max/whisper-word-captions) - Python script for offline word-by-word captions; can write an SRT for Resolve. *(by philippprimisser-max)* `Free` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 0 · updated 2026-10)</sub>

## Gen Media

*Generative AI media tools, including ComfyUI integrations.*

- [comfyUI_DaVinciResolve](https://github.com/barckley75/comfyUI_DaVinciResolve) - ComfyUI nodes connecting generative AI workflows to Resolve. *(by barckley75)* `Free` <sub>(⭐ 50 · updated 2024-06)</sub>

## Linux

*Installation, compatibility, codec, and troubleshooting tools for Resolve on Linux.*

- [autoresolvedeb](https://github.com/psygreg/autoresolvedeb) - Automates downloading and repackaging Resolve via MakeResolveDeb. *(by psygreg)* `Free` `Linux` `Open source (GPL-3.0)` <sub>(⭐ 31 · updated 2026-11)</sub>
- [davinci-helper](https://github.com/H3rz3n/davinci-helper) - Linux companion utilities for Resolve. Fedora family; Debian support planned. *(by H3rz3n)* `Free` `Linux` `Open source (GPL-3.0)` <sub>(⭐ 315 · updated 2025-07)</sub>
- [davinci-linux-aac-codec](https://github.com/Toxblh/davinci-linux-aac-codec) - AAC encoding plugin for Resolve Studio on Linux. *(by Toxblh)* `Free` `Linux` `Studio` <sub>(⭐ 123 · updated 2025-08)</sub>
- [davinci-resolve-checker](https://github.com/Ashark/davinci-resolve-checker) - Checks system configuration and hardware suitability for Resolve. *(by Ashark)* `Free` `Linux` `Open source (GPL-3.0)` <sub>(⭐ 172 · updated 2026-03)</sub>
- [davinci-resolve-linux](https://github.com/flolu/davinci-resolve-linux) - Setup instructions and import/export workarounds (Debian/Ubuntu). *(by flolu)* `Free` `Linux` <sub>(⭐ 273 · updated 2025-03)</sub>
- [davincibox](https://github.com/zelikos/davincibox) - Containerized Resolve dependencies using Distrobox/Podman; aimed at atomic/image-based distributions. *(by zelikos)* `Free` `Linux` `Open source (Apache 2.0)` <sub>(⭐ 1050 · updated 2026-11)</sub>
- [davinconv](https://github.com/gohny/davinconv) - FFmpeg Bash conversion helper for preparing footage for Resolve on Linux. *(by gohny)* `Free` `Linux` `Open source (GPL-3.0)` <sub>(⭐ 23 · updated 2026-01)</sub>
- [drwrap](https://github.com/fedsfarm/drwrap) - Resolve wrapper for codec conversion, clipboard, and drag-and-drop workarounds. Tested on Arch/Hyprland with Studio 21. *(by fedsfarm)* `Free` `Linux` `Open source (GPL-3.0)` <sub>(⭐ 27 · updated 2026-07)</sub>
- [dvcp-vaapi](https://github.com/nowrep/dvcp-vaapi) - VAAPI video encoder plugin for Resolve on Linux. *(by nowrep)* `Free` `Linux` <sub>(⭐ 47 · updated 2025-05)</sub>
- [fedora-resolve](https://github.com/yioannides/fedora-resolve) - Fedora installation scripts. Maintainer warns the method may be obsolete. *(by yioannides)* `Free` `Linux` `Open source (GPL-3.0)` <sub>(⭐ 25 · updated 2026-08)</sub>
- [resolve (container scripts)](https://github.com/fat-tire/resolve) - Container scripts for building and running Resolve on Linux (x86-64 with NVIDIA). *(by fat-tire)* `Free` `Linux` `Open source (MIT)` <sub>(⭐ 302 · updated 2025-08)</sub>
- [Resolve-Linux-Studio-AAC-FDK-Encoder-plugin](https://github.com/hexitnz/Resolve-Linux-Studio-AAC-FDK-Encoder-plugin) - FDK-based AAC audio encoding on Linux. Studio required. *(by hexitnz)* `Free` `Linux` `Studio` <sub>(⭐ 29 · updated 2026-11)</sub>
- [resolve-tumbleweed](https://github.com/Chillsmeit/resolve-tumbleweed) - openSUSE Tumbleweed fixes. Maintainer no longer uses that distribution. *(by Chillsmeit)* `Free` `Linux` `Open source (GPL-3.0)` <sub>(⭐ 21 · updated 2026-08)</sub>
- [VSTForResolveLinux](https://github.com/JaySNL/VSTForResolveLinux) - Experimental VST2/VST3/CLAP bridge for Resolve Studio 21 on Linux. May crash Resolve; see latency limitations. *(by JaySNL)* `Free` `Linux` `Studio 21` `Open source (MIT)` <sub>(⭐ 15 · updated 2026-11)</sub>

## Hardware & Control Surfaces

*Control-surface, MIDI, and Speed Editor tools, plus DIY editing hardware.*

- [AutoHotKey_Bome_MIDI_2_Key](https://github.com/RudyB24/AutoHotKey_Bome_MIDI_2_Key) - Maps incoming MIDI messages to Resolve keyboard shortcuts. *(by RudyB24)* `Free` `Windows` <sub>(⭐ 21 · updated 2022-11)</sub>
- [blackmacro-hardware](https://github.com/KipJM/blackmacro-hardware) - Configurable DIY editing keyboard based on Raspberry Pi Pico 2W. Also by the same developer: [blackmacro-lib](https://github.com/KipJM/blackmacro-lib) (Speed Editor emulation firmware for your own macropad). *(by KipJM)* `Free` `Open source (CERN-OHL-W)` <sub>(⭐ 28 · updated 2026-08)</sub>
- [DeckBridge](https://deckbridge.io) - Stream Deck plugin for Resolve: live playback state, profiles that follow Resolve's pages, dial timecode. *(by DeckBridge)* `Paid` `macOS, Windows` `19-21`
- [DiSE](https://github.com/shaise/DiSE) - DIY speed-editor hardware for Resolve and other video-editing applications. *(by shaise)* `Free` `Open source (LGPL-2.1)` <sub>(⭐ 63 · updated 2023-02)</sub>
- [micro-color-panel-controller](https://github.com/ra100/micro-color-panel-controller) - Prototype support for using the Blackmagic Micro Color Panel outside Resolve. Requires the physical panel. MIT. *(by ra100)* `Free` `macOS, Windows, Linux` <sub>(⭐ 14 · updated 2025-11)</sub>
- [speed-editor-client](https://github.com/JamesBalazs/speed-editor-client) - Go HID client for using the Speed Editor outside Resolve, with a volume-control example. Requires the physical controller. *(by JamesBalazs)* `Free` `macOS, Windows, Linux` `Open source (Apache 2.0)` <sub>(⭐ 12 · updated 2026-04)</sub>
- [SpeedEditorCheatSheet](https://github.com/derwok/SpeedEditorCheatSheet) - Printable Speed Editor reference/cheat sheet. *(by derwok)* `Free` <sub>(⭐ 50 · updated 2024-01)</sub>
- [Unbound editor device customizer](https://github.com/PuzzleEmptyM/Unbound-editor-device-customizer) - Remaps controller buttons and jog-wheel actions outside Resolve. Windows/macOS builds. *(by PuzzleEmptyM)* `Free` `macOS, Windows` <sub>(⭐ 57 · updated 2026-04)</sub>
- [XTouchMini DaVinci Resolve MIDI Adapter](https://github.com/fashberg/XTouchMini-Davinci-Resolve-Midi-Adapter) - Uses a Behringer X-Touch Mini to control Resolve through Windows hotkeys. *(by fashberg)* `Free` `Windows` <sub>(⭐ 30 · updated 2021-02)</sub>

## Database & Project Server Tools

*Tools for Resolve's PostgreSQL project database and collaboration servers.*

- [davinci-resolve-postgresql-workflow-tools](https://github.com/sethgoldin/davinci-resolve-postgresql-workflow-tools) - Automatic project-database backups and maintenance for Resolve's PostgreSQL project server. *(by sethgoldin)* `Free` `macOS, Linux` <sub>(⭐ 104 · updated 2023-03)</sub>
- [Docker-Davinci-Resolve-Project-Server](https://github.com/elliotmatson/Docker-Davinci-Resolve-Project-Server) - Containerized PostgreSQL project server with automatic backups (hosts the shared project database, not the Resolve client). *(by elliotmatson)* `Free` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 329 · updated 2026-11)</sub>
- [Resolve-backup-Postgres](https://github.com/IgorRidanovic/Resolve-backup-Postgres) - PostgreSQL backup scripts for Resolve project databases. *(by IgorRidanovic)* `Free` `macOS, Windows, Linux` `Open source (MIT)` <sub>(⭐ 25 · updated 2018-02)</sub>
- [ResolveCollaboration](https://github.com/jonnyhyman/ResolveCollaboration) - Utilities extending older live-collaboration workflows for Resolve's shared database. *(by jonnyhyman)* `Free` `macOS, Windows` `Open source (GPL-3.0)` <sub>(⭐ 36 · updated 2022-04)</sub>
- [ResolveDB_backup](https://github.com/walter-arrighetti/ResolveDB_backup) - Scheduled PostgreSQL project-server backups. Requires server administration and matching PostgreSQL config. *(by walter-arrighetti)* `Free` `macOS, Windows, Linux` `Open source (GPL-3.0)` <sub>(⭐ 14 · updated 2020-10)</sub>

## Development Resources

*Scripting libraries, API references, and developer tooling for building Resolve tools.*

- [davinci-resolve-api](https://github.com/diop/davinci-resolve-api) - Community Python API documentation. Reference, not the latest official SDK. *(by diop)* `Free` <sub>(⭐ 98 · updated 2019-03)</sub>
- [Davinci-Resolve-Functions-Toolkit](https://github.com/FusionPixelStudio/Davinci-Resolve-Functions-Toolkit) - VS Code toolkit with Resolve API snippets and scripting templates for Lua, Python, and JavaScript. *(by FusionPixelStudio)* `Free` `Open source (MIT)` <sub>(⭐ 11 · updated 2025-03)</sub>
- [dctl-matrix-maker](https://github.com/ctcwired/dctl-matrix-maker) - Python color-matrix solver using paired ColorChecker images; generates a DCTL. Requires colour-science. *(by ctcwired)* `Free` `Open source (CC0)` <sub>(⭐ 21 · updated 2024-07)</sub>
- [dctl-tutorial](https://github.com/thatcherfreeman/dctl-tutorial) - DCTL programming tutorial notes and supporting code. Also by the same developer: [dctl-text-rendering](https://github.com/thatcherfreeman/dctl-text-rendering) (DCTL text rendering example and font header generator). *(by thatcherfreeman)* `Free` <sub>(⭐ 29 · updated 2025-08)</sub>
- [fusionscript-stubs](https://github.com/czukowski/fusionscript-stubs) - Python type stubs providing IDE completion for the Fusion scripting API. *(by czukowski)* `Free` `Open source (MIT)` <sub>(⭐ 16 · updated 2026-11)</sub>
- [openfx-template](https://github.com/gingray/openfx-template) - C++ OpenFX starter template for plugin developers. *(by gingray)* `Free` `macOS` <sub>(⭐ 16 · updated 2021-08)</sub>
- [pybmd](https://github.com/WheheoHu/pybmd) - Python wrapper around the Resolve API. *(by WheheoHu)* `Free` `macOS, Windows` `Open source (LGPL-3.0)` <sub>(⭐ 37 · updated 2026-11)</sub>
- [pydavinci](https://github.com/pedrolabonia/pydavinci) - Higher-level Python package for scripting Resolve. *(by pedrolabonia)* `Free` `Open source (MIT)` <sub>(⭐ 183 · updated 2026-04)</sub>
- [pysion](https://github.com/brunocbreis/pysion) - Python framework for generating Fusion compositions from dictionaries and reusable constructs. *(by brunocbreis)* `Free` `Open source (MIT)` <sub>(⭐ 26 · updated 2023-09)</sub>
- [Spicy-Acorn Fusion Fuse libraries](https://github.com/Spicy-Acorn) - A set of Fusion Fuse libraries for developers: JSON, matrix math, vector math, numeric, and string operations (fusionjson, fusionmatrix, fusionvector, fusionnumber, fusiontext). Some require the lua-matrix / FusionMatrix dependency. *(by Spicy-Acorn)* `Free` <sub>(⭐ 11 · updated 2020)</sub>

## Updates

### November 2026

Added: sh4rk plugins and macro packs, Faceworld Video plugins, DigDeScript text effects, Sisyphos, Audio Visualiser Converter, DeckBridge, DVR Timeline Version Manager, Project Architect, Krispy Tools, Creative Handoff Kit, Lens Imitation OFX, Aerialgrade D-Log LUT Pack, Reelary, Map Animation Toolkit, otio-kit, Bigger Subs, CAM16 Colorfulness Scale, Safe Zone Overlays, OpenEmulsion, whisper-word-captions, ClipDock, Family Travel Editor, Totonoe Skin Retouch, Resolve Telemetry Overlay.

Removed because the link no longer works:

- Blewtoof (site gone).
- Ravi Shankar DCTLs (store site gone).
- FXHome Ignite Pro (hitfilm.com is gone).
- Genesis film emulation (procolor.ist no longer hosts it).
- Contour lookdev (procolor.ist no longer hosts it).
- DELUTS Universe DCTLs (product no longer sold).
- Primestream Xchange (page no longer loads; it was a 2021 press release).

Combined into one entry per developer per category:

- Henry Bobeck (UltimateSaturation) now listed under Henry Bobeck DCTLs.
- gamut-compress, Jed Smith now listed under open-display-transform.
- Rembg-Fuse, RemObj-Fuse, Super-Style-Transfer-Fuse now listed under Akascape.
- Boris FX SynthEyes now listed under Boris FX (Continuum, Sapphire, SynthEyes).
- Anchor Point Corners now listed under Auto-Rename for DaVinci Resolve.
- DaVinci-Resolve-TTS now listed under DaVinci-Resolve-Whisper.
- DaVinciResolve-ClipLister, DaVinciResolve-DynamicText now listed under AfterEffects to DaVinci Resolve.
- blackmacro-lib now listed under blackmacro-hardware.
- dctl-text-rendering now listed under dctl-tutorial.
- Render Queue Monitor (new) now listed under CutMatch.

Cost now shows as a plain text tag, and open-source projects show their license.

## Community Attribution

This awesome list is curated and maintained with contributions from:

- **[/r/colorists](https://reddit.com/r/colorists)**: Professional colorists and color grading enthusiasts sharing their expertise
- **[/r/davinciresolve](https://reddit.com/r/davinciresolve)**: DaVinci Resolve users of all levels contributing resources and tips

### Special Thanks

We extend our gratitude to all community members who have suggested resources, provided feedback, and helped maintain the quality of this list.

## Contributing

Want to add a resource? Please read our [Contributing Guidelines](CONTRIBUTING.md) - the easiest way is through our submission form.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.