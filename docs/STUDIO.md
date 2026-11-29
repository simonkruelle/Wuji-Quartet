<div align="center">

# The studio

**Pick a song, find a plan, play it on one or two real hands, or give a lesson.**
<br>
One browser window, on the laptop next to the piano or on your phone.

<img src="studio/play.png" width="880" alt="The studio's Play page: two hands, notes falling onto the keyboard in step with the hands">

[Project page](https://simonkruelle.github.io/Wuji-Quartet/) · [README](../README.md) · [Runbook](RUNBOOK.md)

</div>

## Start it

```bash
python gui/app.py              # opens http://127.0.0.1:8770
python gui/app.py --tailscale  # also from your phone or MacBook: prints a link with a token
./wq gui                       # the same inside the Docker image
```

It starts the same scripts you would type in a terminal, so nothing works only here. Starting it needs Python with numpy. Pages that need more say so:

| For | You need |
|---|---|
| Retarget, the 3D view, the start pose, the pair check | MuJoCo |
| Filming a plan in simulation | MuJoCo and ffmpeg |
| A hand on this computer | `wuji-sdk` |
| The camera | `pip install -r requirements-camera.txt` |

## A tour in seven pages

The sidebar, top to bottom: **Library · 3D view · Retarget · Hands · Play · Camera · Settings**.

### 1 · Library: pick a song

<img src="studio/library.png" width="880" alt="The studio's library: pieces on the left, the selected piece with its notes and its plans on the right">

- **Tabs:** Ours · Duets · Christmas · Pianists (the 153 recorded FürElise performances) · Mine. A tab shows up once it has pieces.
- **A piece:** Listen, its piano roll and lyrics, Retarget ›, and its plans. Each plan has a score, **3D** and **▶ Play**.
- **Open a plan** to see its simulation scores and video. If there is no video yet, **Film it in simulation**. **Share with the team** moves a plan from your computer into `plans/`.
- **Two hands:** a duet shows Retarget both hands › and ▶ Play both hands.
- **+ Import a MIDI file** (up to 2 MB). It lands in Mine.
- **Too wide for one hand?** Cut a part and simplify it, see [Any song on one hand](#any-song-on-one-hand).

### 2 · 3D view: watch a plan before the hand plays it

<img src="studio/view3d.png" width="880" alt="The studio's 3D view: the recorded pianist's hands, faint, and the simulated robot hand on one keyboard">

- **Any plan, or two plans for two hands**, in simulation over the keyboard. Drag to turn, scroll to zoom, double-click to reset. Speed 100 / 50 / 25 %.
- **The flow strip** shows where the plan came from: Pianist or Score → Taken from it → SBTO → Robot hand.
- **The SBTO chart:** the cost before and after the search, per half second, on the nominal piano, the 5 training setups and 5 unseen ones.
- **With a recorded pianist** (Mozart K.265): the pianist's hands, faint, on the same keyboard and the same clock. Pianist / Robot / Both, and a chart of the wrist path.
- The server simulates a plan once and keeps it in `out/gui/views/`.

### 3 · Retarget: find the motion

<img src="studio/retarget.png" width="880" alt="Retarget: piece, hand, how detailed the search is, and the time it will take">

- **Piece and hand:** right, left, or **Both hands** for a duet (both wrists fixed, one run per hand).
- **Wrist:** fixed (the real hands today), moves (simulation only, needs an arm), or like the pianist (K.265).
- **How detailed:** Reuse, Draft, Standard, Fine or Custom, with the time it will take before you press Start. See [How detailed is the search](#how-detailed-is-the-search).
- **Runs:** the last six, with their log, Stop, ▶ Play, and the cost of each step drawn live while the search runs.

### 4 · Play and Teach: the real hands

- **One hand · Two hands · Teach.** Pick a plan, the tempo (50 / 75 / 100 %) and the hand at the top right ([which hand](#which-hand-moves)).
- **Notes fall onto a keyboard** in step with the hand. **Notes | 3D** switches to the plan's hand in 3D on the same clock.
- **Where the hand goes:** the keyboard from above, the flange position, each finger's key, and how far it is from the Ode to Joy position. A warning shows when a plan needs the hand somewhere else.
- **After a run:** per finger, how far it lagged its command, its peak current and how long it sat at the limit.
- **On the robot computer** the studio first copies a missing or changed plan file there and syncs the clocks.

**Teach** plays the piece through your fingers: the robot hand rests on yours.

| You set | Range |
|---|---|
| Phrase | all, or one of them (about eight notes each) |
| Rounds | 1 to 10, default 3 |
| Pause between rounds | 2 to 20 s, default 5 |
| Speed | 50, 75 or 100 % |
| Fingers | all five, or only the ones you practise |
| Current limit | 0.3 to 1.5 A |

On 16 Nov Sebas took a lesson on Ode to Joy with the limit going down from 1.0 A to 0.3 A. What a learner gains is not measured yet.

**More** on the Play page: the current limit (0.3–1.5 A; not used by the fake hand), fingers, the lead time before the first note (3–40 s), the hands' serial numbers, and **Check the pair in simulation** for two hands.

### 5 · Hands: are both there?

- **One card per hand** (right .111, left .110): does it answer, through which port (Ethernet, USB adapter, Wi-Fi), serial number, firmware, joints online out of 20.
- **Buttons:** Check now · Read serial numbers and joints · Switch both off.
- **Set up the adapter** (robot computer only): the second hand goes through a USB-Ethernet adapter in a USB-A port, and this routes it. Run it again after a reboot or replug.
- **Move one finger:** the index finger 9° and back, twice, at 0.5 A. This is the first motion to try.
- **Ready for two hands?** lists what is left. **Where the hands go** groups every playable plan by hand position; click a song to open it in Play.

> [!WARNING]
> The Hands page always talks to the real hands: the robot computer if one is set in Settings, otherwise this computer. It does this **even when the top bar says Fake hand**. Move one finger moves a real finger.

### 6 · Camera: the hand follows yours

Start the camera, **Calibrate**, then **Hand follows**. Your hand in front of the webcam, Sebas's tracking, the robot hand copies it. Details in [Camera](#camera-how-sebass-code-is-used).

### 7 · Settings

- **The hand target** (also at the top right) and the robot computer: SSH address, folder, Python there.
- **Copy scripts and plans there:** copies `scripts/` and the plan files to the robot computer.
- **Defaults:** current limit for play and for teach (0.3–1.5 A), teach speed, processes for the search, sound.
- Saved to `gui/settings.local.json` on this computer, not in git.

## Which hand moves

Chosen at the top right. It applies to Play and Camera; the Hands page always uses the real hands (see the warning above).

| Choice | What moves | Needs |
|---|---|---|
| **Fake hand** | nothing: the same playback at 1,000 commands a second, sound from the browser | nothing |
| **Hand on this computer** | a Wuji Hand 2 on this computer's network port | `wuji-sdk` here |
| **Hand on the robot computer** | the hands on the RDK X5, through SSH | Settings: address, folder, Python there; key login without a password |

The choice is locked while a hand job runs.

### The band at the top

With a real hand chosen, a band over every page says whether the hands are there.

| Band | Says | Means |
|---|---|---|
| grey | Hands not checked yet · Checking the hands … | press **Check now** |
| green | Both hands connected · Right hand connected · Left hand connected | they answer; the detail line says how many joints and when it was checked |
| red | No hand found | the robot computer answers, the hand does not: power on? network cable in? A hand that answers only over Wi-Fi counts as not found |
| red | Robot computer not reachable | SSH fails: is it on, and on Tailscale? |
| blue | Real hand moving | a job is driving the hand |

- **How often:** every 10 s while the robot computer is the target, otherwise every 60 s. Only while a page is open, and never while a hand job runs. It only reads: the robot computer pings the hands and sends them no command.
- **The hand on this computer is never pinged:** a home Wi-Fi on 192.168.1.x could answer in its place.

## Safety

| What | How |
|---|---|
| **Stop** | A red **■ Stop the hand** in the top bar, shown while a hand job is queued or running. It sends one Ctrl-C to the script, which switches the hand off: the fingers go limp. A second press sends nothing more, and a hand job is never killed harder. |
| **Asking first** | Every action that moves a hand asks first (Play, Teach, Hand follows, Move one finger). The dialog opens on Cancel: Enter alone cancels. Reading and switching off do not ask. |
| **Current limit** | 1.5 A at most: clamped by the server, and refused again by `scripts/wuji_hw.py` before the hand is enabled. |
| **Read back** | `wuji_hw.py` reads the limit back from the hand and refuses to enable it if the hand reports more than was asked. |
| **Confirmed off** | A run counts as finished only after `switched off: confirmed`. If that line is missing, the page says so and offers **Switch the hand off**. Two hands need both. |
| **One at a time** | One hand job at a time; a second start is refused until you stop the first. |
| **Closing the studio** | stops every job, and waits up to 40 s for hand jobs to switch off. |
| **Access** | The server listens on this computer only. With `--tailscale` or `--host`, every other device needs the token link. Requests from other web pages are refused. |

## Any song on one hand

The hands have no arm yet, so each wrist stays in place and reaches five neighbouring keys (six where the thumb also takes the key below). Most songs use more. In the Library, cut a part of any piece that is too wide (a FürElise performance, an imported MIDI file) and pick a version:

| Version | What you get | Plays on |
|---|---|---|
| **One hand, simplified** | the tune, fitted into one hand position | the real hand (wrist fixed) |
| Melody | the top line as played | simulation: the wrist has to move |
| All notes | both hands | simulation: the wrist has to move |

| Option | Choices |
|---|---|
| From, Length | any start; 10, 20 or 40 s, or to the end (at most 180 s) |
| Tune | for files with several instruments: which one plays the tune (the studio guesses, marked ♪) |
| At once | one key, up to 2, up to 3 (chords under the tune) |
| Hand | **Best fit**, or **Like Ode (real hand)**: C5–G5, where the real hand already played Ode to Joy, Jingle Bells and Saints |
| Tempo | as played, 75 % or 50 % |

The page shows the result before you save it: notes, keys, how many keep their pitch, how many were too fast. Listen plays exactly that version. **Make it › Retarget** saves it to `assets/library/` (Mine) and opens Retarget with the wrist fixed.

<details>
<summary><b>How the simplified version is made</b> (<code>gui/simplify.py</code>)</summary>

1. **Melody:** the highest note of every chord, from middle C up.
2. **Tempo:** optional, 75 % or 50 %.
3. **Thinning:** notes closer than 150 ms are left out, short ones first. Ornaments go; the tune stays. 150 ms is Korobeiniki, the fastest optimised plan.
4. **Keys:** inside a phrase, every step between two notes stays exact: a tune is recognised by its steps, not by its pitch names.
   - Where a phrase does not fit the five keys, the tune moves to another key, preferably where a phrase starts. The preview says how often.
   - The first version kept pitch names and folded notes by octaves. On the real hand, 15 Nov, Fly Me to the Moon and Stille Nacht were not recognisable that way: it kept only 39 % and 64 % of their steps.
   - A note the hand cannot reach takes the nearest key that still goes up or down as the tune does.
   - Hand positions of shared plans come first, so Reuse works and the result needs no search.
5. **Repeats:** a key struck again within 250 ms is left out. 250 ms is Jingle Bells' repeated E.
6. **One finger, two keys:** where the thumb owns two keys, it changes key only with 0.3 s between notes and lets go 0.1 s early.
7. **Chords (up to 2 or 3):** under each melody note go the hand's keys that carry a note the pianist struck at the same moment, with either hand. Exact pitch names only, the bass note first, never two keys a step apart, one key per finger. The melody stays on top.

</details>

<details>
<summary><b>Tested pieces</b></summary>

Reuse only (no search), simulation on the five training setups and five unseen ones:

| Excerpt | Notes | Training | Unseen | Wrong keys |
|---|:--:|:--:|:--:|:--:|
| K.265 theme, one key | 40 | 35–40 | 39–40 | 0 |
| K.265 theme, up to 2 (19 chords) | 59 | 45–59 | 57–59 | 0 |
| Clair de Lune from 1:00, one key | 35 | 29–34 | 29–34 | 0–1 |
| Clair de Lune from 1:00, up to 3 (21 chords) | 60 | 49–56 | 51–56 | 0–4 |

- **Chopin Nocturne Op. 27 No. 2,** 0:30, 40 s, 75 %: 112 notes. Reuse in 24 s; 94–106 of 112 on the training setups; played on the fake hand, Stop confirmed.
- **Christmas songs:** with Like Ode (real hand), 77–89 % of each tune's steps stay exact; the tune moves key 3–10 times per verse. Stille Nacht, Kling Glöckchen and Fly Me to the Moon on the Ode position, one key at a time: 39, 48 and 52 notes, all of them on all ten setups.
- A checker over eight pieces × three settings found no finger asked to be in two places and no key struck again too soon.

</details>

<details>
<summary><b>Christmas songs and pop songs</b></summary>

- **Christmas:** fourteen songs, each verse 1 as a hymnbook setting: the tune is part 1, the setting's other parts accompany it, and the lyrics' first line shows under the title. CC0 settings from Wikimedia Commons and public-domain files from the Open Hymnal; every melody is public domain. The list with links is in [assets/songs/README.md](../assets/songs/README.md).
- **Pop songs:** a MIDI file of a pop song usually holds a whole band. Import it, then pick the **Tune** (the studio guesses the part that plays one note at a time, moves mostly by step, lasts most of the song and sits in the singing range; "vocal" or "melody" in a name counts extra). Drums are always left out. Chords under the tune come from every instrument that strikes a note at that moment.
- Imports and cut parts live in `assets/library/`, which git ignores: someone else's arrangement of a song under copyright stays on your computer.

</details>

## How detailed is the search

| Level | Tries per round × rounds | Ode to Joy, 62 notes, 10 processes |
|---|:--:|:--:|
| **Reuse** | no search: takes over what the search learned on Ode to Joy, per finger | about 17 s |
| Draft | 24 × 3 | about 4.5 min |
| **Standard** | 48 × 6, every optimised plan in this repo | about 16 min |
| Fine | 96 × 8 | about 42 min |
| Custom | your numbers | shown before you start |

The estimate starts from the reference computer (an 8-core desktop) and uses this computer's own speed after its first search.

<details>
<summary><b>Retarget › More</b></summary>

| Setting | Range | Default |
|---|---|---|
| Tries per round | 8–192, in steps of 8 | 48 |
| Rounds | 1–12 | 6 |
| Kept per round | 2–32 | 8 |
| Step | 0.25–1 s | 0.5 s |
| Wrist knots (moving wrist) | every 0.1–0.5 s | 0.2 s |
| Test setups | Auto, Wide, Mild | Auto |
| Processes | 1 to the number of cores | |
| Seed | 0–9999 | |
| Start from Ode | on or off | on |

The output goes to `out/<name>`; a name in use gets `_2`, `_3`. The command it will run is shown before you start.

</details>

## Camera: how Sebas's code is used

```
webcam ─► scripts/camera_track.py ─► "T <time> <20 joint angles>" per frame ─► scripts/hand_follow.py ─► hand
          MediaPipe landmarks +                                                 200 Hz, our hand session
          features() and retarget()                                             (limits, confirmed switch-off)
          from scripts/teleop.py
```

| Camera › More | Range | Default |
|---|---|---|
| Camera | 0–9, or a video file | as saved in Settings |
| Smoothing | 0.1–1 | 0.4 |
| Current limit | 0.3–1.5 A | 0.5 A |
| Fastest | 0.5–6 rad/s | 3 rad/s |
| Thumb follows | on or off | on |
| Mirror finger spread | on or off | off |
| **Open hand only** | a button: a quick calibration that sets only the zero point | |

- **Calibrate** shows four poses over the camera picture. Each gives you 1.5 s to get into it, then records 3 s.
- Every session is recorded to `out/teleop/<YYYYmmdd_HHMMSS>/`. **Download** fetches the 8 MB hand model.
- The hand can be on another computer: the page pipes the lines through SSH.

<details>
<summary><b>Calibration in detail</b></summary>

| Pose | What you do | What it sets |
|---|---|---|
| Open hand | flat, fingers together, thumb next to the index finger | the zero point of every joint |
| Fist | all four fingers curled as far as they go | finger base, middle and tip: your full curl gives the robot's full curl (1.3 / 1.4 / 1.1 rad) |
| Spread wide | fingers and thumb as far apart as they go | finger spread (index 0.4, ring −0.3, pinky −0.5 rad) and thumb swing (−1.0 rad) |
| Thumb across | thumb tip on the base of the little finger | thumb base (1.2 rad) |

- Each joint gets one gain: the robot angle the pose should reach, divided by the angle your hand gave in that pose (the median of its frames): `fit_calibration()` and `CAL_POSES` in `scripts/teleop.py`.
- A pose says **redo** when it has fewer than 15 frames or more than a third of its joints could not be fitted.
- The result goes to `out/camera_calibration.json`, with the raw medians of each pose. The camera loads it at the next start. **More › Open hand only** resets only the zero point.
- `scripts/teleop.py` is Sebas's file, updated 2026-11-15. The angle maths lives in `scripts/hand_features.py`, which needs no Wuji SDK. Run on its own, `teleop.py` still needs his `handlib` module from the folder above the repo.
- Tested with a recorded video, not a live person: the steps, the recording, the fit and the save work. Whether the gains improve the mapping is not checked yet.

</details>

## What has run on the real hands

| Page | On the real hands |
|---|---|
| Play, one hand and two hands | yes, through the robot computer; five pieces with both hands on 15 Nov |
| Teach | lessons on the real right hand, Ode to Joy, 16 Nov, current limit 1.0 A down to 0.3 A |
| Camera | not from the studio yet |

<details>
<summary><b>Start options</b></summary>

| Command | Does |
|---|---|
| `python gui/app.py` | serves http://127.0.0.1:8770 and opens your browser |
| `--port 8771` | another port |
| `--no-browser` | does not open a browser |
| `--tailscale` | also listens on this computer's Tailscale address and prints a link with a token for your other devices; stops if Tailscale is not running |
| `--host <address>` | listens on another address; every other device needs the token (`--no-token` turns it off) |
| `--new-token` | a new token: every link given out before stops working |
| `./wq gui` | inside the Docker image. Linux uses the host network and can drive a hand; Mac and Windows run simulation only, on 127.0.0.1 |

The token is kept in `out/gui/token`, so a restart keeps the link. Extra host names go in the `WQ_HOSTS` environment variable.

</details>

<details>
<summary><b>What is saved</b></summary>

| Where | What |
|---|---|
| `out/gui/jobs.json`, `out/gui/logs/` | every job and its log; jobs running at a restart show as "interrupted" |
| `out/gui/timing.json` | this computer's speed, for the search estimate |
| `out/gui/dry/<plan>.npz` | what a fake-hand run would have sent |
| `out/teleop/<YYYYmmdd_HHMMSS>/landmarks.npz` | per camera frame: 21 hand points and the 20 joint targets |
| `plans/*/theme_q_1khz.npz`, key `P` | per note: when down, when up, how deep, sideways, forward, as found by the search |
| `plans/*/hw_*.npz` | commanded and measured joint angles of every real run |

</details>

<details>
<summary><b>Files</b></summary>

| File | Role |
|---|---|
| `gui/app.py` | the server: the pages and the action behind every button |
| `gui/jobs.py` | background runs with logs; one search and one hand run at a time |
| `gui/library.py` | finds pieces and plans, imports, cuts |
| `gui/planner.py` | hand positions for a piece, the optimiser command, the time estimate |
| `gui/simplify.py` | any song on one hand |
| `gui/startpose.py` | where the fingertips start, from the plan's first frame (MuJoCo) |
| `gui/static/` | the pages, in plain HTML, CSS and JavaScript, no build step: `core.js` (top bar, band, log), `pages.js` (Library, Retarget), `pages2.js` (Play, Camera, Settings), `hands.js`, `viewer.js` (3D) |
| `gui/settings.local.json` | this computer's settings, not in git |

</details>

## Not tested yet

| What | Why |
|---|---|
| The camera with a live webcam | the test computer has none: tested with a video file |
| A second device over Tailscale | tested through the Tailscale address from the same computer |
| Teaching: what a learner gains | lessons ran on the real hand; nobody has measured the effect. The defaults (1.0 A, 50 % speed) are still a guess |
| macOS and Windows | written for them, run on Linux only |
