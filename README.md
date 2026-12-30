# Daily Etude · 每日视奏

A one-page web app that writes new sight-reading music every day. It currently covers alto saxophone, with a focus on California All-State band and jazz preparation. The interface is available in English and Chinese.

**Open it: https://joychester.github.io/daily-etude/**

[中文说明](#中文说明)

## What it does

- **Daily set.** About 45 minutes: scales, newly generated reading pieces, improvisation over changes, and one real piece drawn from a list. The set stays the same all day, and *New set* replaces it.
- **Generated pieces.** Technical, lyrical, swing, ballad and Latin, with a choice of key, time signature, length and five levels.
- **Reading mode.** A study countdown, a count-in, then a metronome and backing track. Rate the piece afterwards and the level adjusts from the next day.
- **Record and score.** Press *Record*, get a 3-2-1 count in tempo, and play. Notes turn green or red as you go, recording stops at the last bar, and a report shows the score, marked mistakes, timing, intonation and what to practice next.
- **Phones and tablets.** While you read or listen, the score fills the screen and turns its own pages. *Score only* shows the music without playing. Landscape gives larger notes and more bars per line.
- **Print.** One piece or the whole daily set, each piece starting on a new page, sized for US Letter.
- **Start anywhere.** Tap a note and the demo starts there. Tap another while it plays to jump. **Hear from start** plays from the top again.
- **Piece list.** Click a real piece to see how to practice it, find recordings, or mark it done.
- **Playback.** The demo uses sampled alto saxophone at real alto pitch, with slurs, accents and dynamics from the score. Backing is synthesized. Tempo is adjustable.
- **Piece codes.** Every piece has a code such as `SW3-203-7F2K`. Entering it opens the same music again.
- **Audition notes.** Requirements posted for 2027 and the band solos from past years.
- **Practice log.** The last 28 days and the current streak.

## How hard are the pieces?

| Level | Swing | Ballad | Latin | Based on |
|---|---|---|---|---|
| 3 | 120 | 64 | 154 | 2027 junior high alto jazz etudes |
| 5 | 172 | 70 | 220 | 2027 high school alto jazz etudes |

Numbers are quarter notes per minute. Only the jazz levels were set against official etudes. Technical and lyrical levels are estimates.

The pieces are built by rules, not written by a composer. They train reading and rhythm, and do not replace the set solos and etudes. Always check the current requirements at [cbda.org/auditioning](https://cbda.org/auditioning/).

## Run it locally

There is no build step. Serve the folder. Opening `index.html` directly also works, but the demo then falls back to a synthesized tone:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

An internet connection is needed to load the notation library and fonts.

## Update the site

GitHub Pages serves the `main` branch from the root folder. One-time setup: **Settings → Pages → Deploy from a branch → main, / (root)**. After that, every push to `main` updates the site within a few minutes.

## Inside `index.html`

| Part | What it holds |
|---|---|
| `SC`, `NUM`, `P` | Chord scales, chords and progressions |
| `R` | Rhythm cells for each style, with a minimum level |
| `RANGE`, `keysFor` | Note range and keys for each level |
| `gen()`, `scale()` | Build a piece or a scale sheet from its code |
| `toAbc()` | Turns a piece into ABC notation |
| `plan()`, `play()` | Audio timing and playback with Web Audio |
| `focus()`, `follow()` | Full-screen reading view and page turns |
| `paper()` | Print layout |
| `Ear`, `yin()` | Microphone pitch tracking |
| `grade()` | Aligns what was played with the score and marks each note |
| `record()`, `report()` | Recording flow and results |
| `LIB` | List of real pieces |
| `EX`, `ROT` | Audition requirements and past solos |
| `EW`, `EA`, `T()` | English and Chinese text |

Changing the generator changes the music behind existing piece codes.

## How recording is scored

Pitch is tracked every 10.7 ms with the YIN method, split into notes and aligned with the written part, so one slip does not spoil the rest. A constant delay from the device or player is removed first, and so is overall tuning, which is reported separately.

`score = right notes × (0.70 + 0.25 × rhythm + 0.05 × intonation)`

It was checked with simulated performances built from sampled alto saxophone, not yet with a range of real players and rooms. Treat the score as a way to compare your own attempts. It does not judge tone, dynamics, articulation or phrasing.

## Data and privacy

There is no account or server. Recordings are analyzed in the browser, never uploaded, and dropped when you leave the piece. Only the scores are kept. Settings, saved pieces and the practice log stay in the browser's local storage. They do not sync between devices, and clearing browser data removes them.

## Credits

The demo sound in `alto-sax.mp3` is adapted from FluidR3 GM, via [midi-js-soundfonts](https://github.com/gleitz/midi-js-soundfonts), under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/us/). Notes were trimmed, retuned, leveled and looped.

Music notation is drawn with [abcjs](https://github.com/paulrosen/abcjs). This project is not affiliated with CBDA or the California Alliance for Jazz.

---

## 中文说明

每天自动生成新视奏谱的单页网页应用。目前支持 alto saxophone，主要用于准备加州 All-State 管乐团和爵士乐团的考试。页面顶部可以切换中文和英文。

**直接打开：https://joychester.github.io/daily-etude/**

- **每日一套：** 约 45 分钟，包括音阶、新生成的视奏谱、和弦即兴，以及抽到的一首真实曲目。
- **随机生成：** 技术、抒情、Swing、Ballad、Latin，可选调、拍号、长度和五级难度。
- **视奏模式：** 先倒数读谱，再听预备拍开始，带节拍器和伴奏。吹完选感觉，第二天起自动调整难度。
- **录音打分：** 点“录音打分”，倒数 3、2、1 后开始吹。谱上实时标出对错，吹完自动停止，给出分数、错音标记、节奏和音高情况，以及接下来该练什么。
- **手机和平板：** 视奏和示范时曲谱全屏显示并自动翻谱。“只看谱”可以单独显示曲谱。手机横屏时谱子更大。
- **打印：** 可以打印当前一首，或打印当天整套。
- **从任意音开始听：** 点谱上的音，示范就从那里开始；播放时点别的音会直接跳过去。点“从头听”回到开头播放。
- **曲目列表：** 点一首真实曲目，可以看练法、找录音、标记练完。
- **谱号：** 每首谱都有编号，输入后可以重新打开同一首。
- **考试要求：** 2027 届公布的内容，以及往年的管乐团独奏曲。

**难度：** 爵士的难度 3 和 5 参考了 2027 届初中组和高中组的 alto etude，技术和抒情练习的难度是估计值。随机谱练的是读谱和节奏，不能代替指定曲目。考试要求以 [CBDA 官网](https://cbda.org/auditioning/)为准。

**更新网站：** 在 Settings → Pages 开启一次后，每次推送到 `main`，网站都会在几分钟内自动更新。

**数据：** 设置、收藏和练习记录只存在当前浏览器里，不会跨设备同步，清除浏览器数据后会丢失。
