---
layout: post
title: 'ffmpeg-skill: Video Editing for AI Agents... One Command and Self-Verification'
category: ai
author: GNUTUX
excerpt: >-
  ffmpeg-skill is a coding-agent skill that turns your text instructions into
  real video editing via local FFmpeg. Say what should change, and it does it in
  one call and one encode, then checks the file it wrote. Captions, vertical
  video, pauses out, loudness — no cloud, no API keys.
image: ffmpeg-skill-gnutux-en.jpg
tags:
  - ffmpeg-skill
  - FFmpeg
  - Video Editing
  - AI Agents
  - Claude Code
  - Cursor
  - Codex
  - MCP
  - Open Source
  - MIT
also_in:
  - tech-news
date: 2026-12-31T11:02:00.000Z
lang: en
slug: ffmpeg-skill-video-editing-ai-agents
---

## Say It... and It Is Done

In a world where AI agents are appearing rapidly, **ffmpeg-skill** answers a practical question: **Can I ask for video editing in natural language, and have my agent do it in one call?**

The answer: yes. **ffmpeg-skill** is a coding-agent skill that turns your text instructions into real video editing via local **FFmpeg**. You say what should change, and it does it in **one call and one encode**, then **checks the file it wrote** .

The project is licensed under **MIT**, and works with **Claude Code**, **Cursor**, **Codex**, **Gemini CLI**, **GitHub Copilot**, **OpenCode**, and **Muse Code**, with no cloud and no API keys .

## Install: One Line

```bash
npx ffmpeg-skill setup
```

The command puts the skill where your agent looks for it, and gets **FFmpeg** if it is missing. It needs no Python, no graphics card, and no account .

### For Speech Captions (Optional)
To caption what is said, and to remove filler words ("ums"), it needs something to listen with:
- **Whisper small** (250 MB), runs on your machine without Python: `npx ffmpeg-skill setup speech`
- Or any listener you like (whisper.cpp, faster-whisper, Parakeet) with one setting

Everything else works without it .

### As an MCP Server (for Apps Without a Shell)
```json
{"mcpServers": {"ffmpeg-skill": {
  "command": "npx", "args": ["-y", "ffmpeg-skill", "mcp"],
  "env": {"FFMPEG_SKILL_ROOTS": "/Users/me/Movies"}}}}
```
Four tools (`edit`, `make_short`, `look`, `tool`), under **1,000 tokens** for the whole list. `FFMPEG_SKILL_ROOTS` names the folders it may read and write .

## What Does It Do?

### Example: "Cut the pauses, make it vertical, add captions"
Your agent makes one call:
```bash
ffmpeg-skill make short talk.mp4 --title "Say what should change"
```
And reads the answer:
```
talk_short.mp4
1080x1920, 5.6 s, all 7 checks passed
took out 7.4 of 13.0 s: 5 ums and the pauses
face in the frame in 28 of 28 looks
2 captions from whisper small
title over the first seconds
loudness -14.1 LUFS
before and after: talk_short.png
```

It listened for where nobody talks, kept the speaker in an upright frame, wrote each word as it is said, set the loudness the apps play at, and then **measured the file** .

## Three Core Commands

### 1. `edit`: Say What Should Be Different
Any number of wishes in one call, in any order. The picture is encoded **once**, however many there are .

```bash
ffmpeg-skill edit talk.mp4 -o out.mp4 --from 0:15 --to 0:25 \
  --frame 9:16 --captions auto --logo logo.png --lufs -14
```

| You want | You add |
|---|---|
| a part of it, or without a part | `--from 0:10 --to 0:40` · `--last 5` · `--only 0:05-0:09,1:00-1:04` · `--cut 12-15` |
| several clips in one | `edit a.mp4 b.mp4@5-12 -o out.mp4`, with `--crossfade 1` |
| another shape, following a face | `--frame 9:16` · `1:1` · `4:5`, or `--bars` or `--fit blur` |
| ready for a place | `--for tiktok` · `reels` · `shorts` · `x` · `linkedin` · `youtube` |
| words on it | `--captions subs.srt` · `--captions auto` · `--title "..."` · `--logo logo.png` |
| somebody out of a green screen | `--behind harbour.mp4`, or a photo |
| other sound | `--lufs -14` · `--clean` · `--music song.mp3` · `--mute` |
| no pauses, another speed | `--no-pauses` · `--no-ums` · `--speed 2` · `--fade 1` |
| other light | `--brightness +10%` · `--contrast +10%` · `--grayscale` |
| a small file | `--max-mb 10` · `--smaller` · `--size 720p` |
| something that is not a video | `-o clip.gif` · `-o sound.mp3` · `-o frame.jpg --at 4` · `-o talk.srt` |

### 2. `make short`: A Talk Becomes a Clip
If it is too long for the place, it writes nothing, lists the sentences by number, and your agent picks the ones worth keeping :

```
$ ffmpeg-skill make short talk.mp4 --max-seconds 8
1 (1.7 s) Hey, hello there.
2 (1.6 s) Well, good morning.
...
without its pauses this is 20.7 s and may be 8 s: name the sentences to keep
ffmpeg-skill make short talk.mp4 --keep NUMBERS
```

### 3. `review`: Do It by Hand, or Have the Last Word
```bash
ffmpeg-skill review talk.mp4
```
It opens in your browser. Strike a word and the picture is cut there; type a title, drag the frame, pick a colour, and see it at once. **Make it** writes the file **with no agent and no tokens** .

## Checked, Not Assumed

Every file that is written is opened again and measured: its size and shape, its length, its frame rate, whether the sound is there and as loud as it should be, whether it stays under the limit you gave. **What did not come out right is said first**, and what cannot be measured is reported as not measured. A file that is already there is replaced only when you say `--overwrite`, and your source is **never touched** .

## Why Not Let the Agent Write FFmpeg Itself?

It can. This is what it costs. The same **24 everyday requests**, three times each way; the files were measured, what the agent said about them was not read :

| Way | Right | Tokens | Time | Commands |
|---|---|---|---|---|
| FFmpeg alone | 70 of 72 | 20,129 | 3 min 32 s | 39 |
| ffmpeg-skill 4.40 | 67 of 72 | 24,666 | 5 min 30 s | 51 |
| **ffmpeg-skill 5.0** | **72 of 72** | **6,157** | **2 min 16 s** | **27** |

**ffmpeg-skill 5.0** came out **72 of 72** right, with roughly a third of the tokens, and in less time .

### And How Much Quicker Than 4.x?

The same jobs on the same files, four processor cores, the middle of three rounds :

| Job | 4.40 | 5.0 | 5.5 | Improvement |
|---|---|---|---|---|
| All of the picture, then close from 4 s on | 19.7 s (5 calls) | 6.1 s (3) | **2.1 s (1)** | **9.5×** |
| Cut, vertical, captions and loudness together | 90.7 s (3) | 18.6 s (1) | **18.3 s (1)** | **5.0×** |
| The loudness set | 17.7 s | 5.1 s | **4.8 s** | 3.7× |
| Pauses taken out | 45.8 s | 17.1 s | **17.3 s** | 2.6× |
| Vertical for Shorts | 74.8 s | 33.0 s | **31.8 s** | 2.4× |
| 30 seconds, to the frame | 27.5 s | 11.8 s | **10.9 s** | 2.5× |
| Captions on the picture | 59.5 s | 31.3 s | **31.8 s** | 1.9× |

A long encode takes as long in 5.5 as in 5.0: there it is **FFmpeg** that works. What came down since is everything around it, and the number of calls .

## What Is Inside?

One program. It brings its **eyes** (it finds faces), its **ears** (it hears where somebody speaks, and with a speech model what they say), and its **letters** (text in any script your fonts have). Basic editing needs **FFmpeg and ffprobe 6.1 or newer**. It works **offline** without Python or a GPU .

### 41 More Tools, for When One Thing Has to Be Exactly So

| Tool | Function |
|---|---|
| `audio` | Clean up a voice, lay music under it, levels, fades, channels |
| `background` | A clip of one colour or a gradient, also see-through |
| `batch` | The same steps for every file of a folder |
| `broll` | Show another clip for a while, and come back |
| `caption` | Captions from SRT, ASS, text or speech |
| `check` | Does a file meet a place's rules, or yours |
| `color` | Exposure, contrast, white balance, curves, LUTs |
| `crop` | Keep one rectangle of the picture |
| `cropdetect` | Find black bars |
| `cut` | Keep one stretch or several |
| `deinterlace` | Make interlaced footage progressive |
| `denoise` | Less noise and grain |
| `export` | A file for delivery with a place's settings |
| `fit` | Another size, shape or length |
| `freeze` | Hold one frame for some seconds |
| `graphics` | Titles, name tags, chapters, countdowns |
| `grid` | Several clips side by side |
| `insert` | A still picture as a clip |
| `join` | Clips one after the other, with transitions |
| `look` | One picture that shows what is in a video |
| `loop` | Repeat a clip |
| `loudness` | Set the loudness (EBU R128) |
| `metadata` | Chapters, title, artist, tags |
| `multicam` | Line up several cameras by their sound |
| `overlay` | Lay a logo, a text or another video on the picture |
| `pad` | Black and silence before or after |
| `probe` | What a file is: length, size, rate, codecs |
| `proxy` | A small copy to work with |
| `redact` | Blur, pixelate or fill in a rectangle |
| `render` | A whole edit, written down in one project file |
| `report` | A page about a delivery: before and after, loudness, checks |
| `reverse` | Play backwards |
| `scenes` | Find cuts, loud moments |
| `sequence` | Numbered pictures become a video |
| `silence` | Take silences and filler words out |
| `speedramp` | Different speeds along one clip |
| `sphere` | A flat view out of a 360° video |
| `stabilize` | Steady a shaky picture |
| `straighten` | Turn a tilted picture by any angle |
| `sync` | Line up two recordings by their sound |
| `verify` | Run the tools on your own footage |
| `waveform` | The sound as a moving picture |

## Settings: Environment Variables (None Required)

| Variable | Function |
|---|---|
| `FFMPEG_SKILL_ROOTS` | Folders it may read and write |
| `FFMPEG_SKILL_READ_ONLY` | `1`: `probe`, `check` and `cropdetect` write no file |
| `FFMPEG_SKILL_TIMEOUT` | Seconds one FFmpeg run may take (1800 default) |
| `FFMPEG_SKILL_HW` | `1`: the single tools encode on the graphics card |
| `FFMPEG_SKILL_ENCODE` | How the single tools encode |
| `FFMPEG_SKILL_CACHE` | Where is kept what was heard and seen |
| `FFMPEG_SKILL_MODELS` | Where the speech models lie |
| `FFMPEG_SKILL_LISTENER` | Another program that listens in place of the built-in model |
| `FFMPEG_SKILL_USAGE_LOG` | `1` or a file: a line for each run |

## Privacy and Security

**Does my footage leave my machine?** Built-in editing runs **locally**. Installation and speech model downloads need network access. Check how your agent, optional workers and renderer projects handle media, transcripts and logs .

**Can I open untrusted uploads?** Isolate the job before probing or editing. Use an up-to-date FFmpeg build, no network or credentials, read-only inputs and separate output. **The skill does not create a sandbox** .

**Which languages can it caption?** It writes captions in the language that is spoken, in any script your fonts have. The speech model is fetched once with `setup speech` (250 MB) .

## What Became of the 41 Tools of 4.x?

They are all still there, under their names, for when one thing has to be exactly so. An agent no longer has to know them: `edit`, `make short` and `review` cover the everyday work .

## New in 5.6

- **Cut between two speakers** using approved screen positions and a turn list or a saved diarization result
- **Preview the switches** before rendering
- `--caption-clock source` for a subtitle file timed to several original clips
- **Choose the opening from one take and the answer from another**
- **Compare repeated lines** in the transcript, time a title to a word, and check every join in the finished video
- **The local takes workflow** brings the editing steps of video-use into the Rust program

## Conclusion

**ffmpeg-skill** is not just another tool. It is a **bridge** between natural language and the power of FFmpeg. Instead of your agent writing long, complex FFmpeg commands (and getting them wrong), you ask for what you want in plain language, and it does it in **one call**, then **checks the result** and makes sure it is right.

And most importantly: **fully local**. No cloud, no API keys, no accounts. Your footage stays on your machine. And the license is **MIT**.

Whether you are a content creator wanting to cut a long video into Shorts, a developer wanting to automate video editing in a pipeline, or a user wanting to remove pauses and add captions quickly, **ffmpeg-skill** offers that in one command.

## Quick Links

[GitHub Repository: kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)

[Official Website: kajisho5.github.io/ffmpeg-skill](https://kajisho5.github.io/ffmpeg-skill/)

[Isolation Guide](https://github.com/kajisho5/ffmpeg-skill/blob/main/docs/isolation.md)

[Privacy Notes](https://github.com/kajisho5/ffmpeg-skill/blob/main/PRIVACY.md)

[Paper: What Is Verification-Driven Coding?](https://doi.org/10.5281/zenodo.23720216)

Published in Artificial Intelligence
