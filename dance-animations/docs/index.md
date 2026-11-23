---
layout: doc
title: Dance Animations documentation
# Google truncates the snippet around 160 characters, so everything that matters
# has to fit inside that. The full feature list lives on the page itself.
description: 12 looping Humanoid dance animations and an idle for Unity — breakdance, salsa, waltz, Macarena, Bollywood, twist and more — with closed paths and planted feet.
parent: Dance Animations
parent_url: /#dance-animations
og_image: /img/360110.webp
nav_blurb: 12 looping dances and an idle — breakdance, salsa, waltz, Macarena, Bollywood, lambada and more — with an interactive preview library
store:
  - url: https://assetstore.unity.com/packages/slug/360110
---

**Dance Animations** is a library of **12 dance animations** and an **idle** for
Humanoid characters: Breakdance, Cabbage Patch, Casual Dance, Egyptian Style,
Elvis Style, Bollywood, Lambada, Macarena, Salsa, Twist, Walk & Dance and Waltz.

Every clip is a **seamless loop** of the whole dance at its original tempo:

- dances that travel or turn come back to where they started, so a loop doesn't
  drift across the floor;
- the feet are planted on the floor in the clips themselves — no runtime foot IK
  is needed on the sample character;
- hands, arms and legs were checked for intersections throughout each loop and
  across its restart.

The pack also includes a sample character, a showcase Animator controller and an
interactive animation library in a lit URP studio, where you can preview any
dance on your own character.

It is an animation library, not a rhythm game, a beat-synchronisation system or a
gameplay character controller.

## Requirements

- **Unity version:** tested with Unity 6000.5.7f1 and URP 17.5.0. Other versions
  have not been verified.
- **Rig:** Humanoid, with a valid Avatar. The clips rely on Mecanim retargeting,
  so Generic and Legacy rigs are not supported.
- **Render pipeline:** any, for the animations. The sample scene, the studio and
  the sample character's materials are URP — see
  [Render pipelines](#render-pipelines).
- **Sample controls:** mouse and keyboard.

The sample uses Unity's built-in IMGUI and Playables. It needs no Input System,
Cinemachine, TextMeshPro, font download or other DevEloop pack.

## Video

- [**Dance Animations 2.0.0**](https://youtu.be/i-OUldGfzv0){:target="_blank" rel="noopener"} —
  all 12 dances in full, in the URP preview studio.

## The dances

![The 12 dances on the sample character in the studio: Breakdance, Cabbage Patch, Casual Dance, Egyptian Style Dance, Elvis Style Dance, Bollywood Dance, Lambada, Macarena, Salsa, Twist, Walk & Dance and Waltz](/dance-animations/docs/img/all-dances.webp){: width="1200" height="800"}

Each animation is one FBX file in `Animations/` with one clip inside. Durations
are for one loop at speed 1.

<div class="table-scroll" markdown="1">

| Animation | FBX file | Clip / controller state | Loop, s |
|---|---|---|---:|
| Idle | `Idle.fbx` | `idle` | 4.600 |
| Breakdance | `Breakdance.fbx` | `breakdance` | 9.367 |
| Cabbage Patch | `CabbagePatch.fbx` | `cabbage_patch` | 6.200 |
| Casual Dance | `CasualDance.fbx` | `casual_dance` | 5.000 |
| Egyptian Style Dance | `EgyptianStyle.fbx` | `egyptian_style` | 5.800 |
| Elvis Style Dance | `ElvisStyle.fbx` | `elvis_style` | 13.333 |
| Bollywood Dance | `BollywoodDance.fbx` | `bollywood_dance` | 25.333 |
| Lambada | `Lambada.fbx` | `lambada` | 18.167 |
| Macarena | `Macarena.fbx` | `macarena` | 25.200 |
| Salsa | `Salsa.fbx` | `salsa` | 32.433 |
| Twist | `Twist.fbx` | `twist` | 5.933 |
| Walk & Dance | `WalkAndDance.fbx` | `walk_and_dance` | 7.300 |
| Waltz | `Waltz.fbx` | `waltz` | 13.700 |

</div>

The durations are rounded to the millisecond; read `AnimationClip.length` if you
time gameplay events against a clip.

All 13 clips are imported as **Humanoid** with **Loop Time** on. The dances are
sampled at 240 FPS, which keeps fast foot contacts accurate between frames; the
idle at 30 FPS. The sampling rate doesn't change their speed or duration.

A few dances are worth knowing before you place them in a scene:

- **Breakdance** is the full 8.833-second routine followed by two short closing
  steps that bring the dancer back to the starting spot.
- **Lambada** travels about 2.4 metres during the loop and returns.
- **Macarena** makes four quarter-turns — one full circle per loop — with small
  jumps between them.
- **Waltz** makes five full turns and closes its path.
- **Bollywood Dance** has high leg swings and short moments with both feet off
  the floor.
- **Idle** is a calm standing loop with the feet planted — the natural state to
  return to between dances.

## What is in the package

Everything lives under `Assets/DevEloop/DanceAnimationsPack/`:

| Folder | Contents |
|---|---|
| `Animations/` | The 13 FBX files and `dance_animations_controller.controller` |
| `Character/` | The sample character — model, prefab, three URP materials, textures |
| `Samples/` | `DanceLibrary.unity`, the studio materials and textures, scripts and optional URP settings |
| `Materials/`, `Scripts/` | Legacy floor material and camera script from 1.x |
| `AI/Skills/` | Five skills for AI coding assistants |

## Try the sample first

Open `Samples/DanceLibrary.unity` and press Play. Select a dance in the list on the
left, or type in the search field to filter by name.

![Lambada on the sample character in the studio: a soft pool of light on a matte wood floor, with dark walls behind](/dance-animations/docs/img/lambada.webp){: width="1200" height="800"}

The library plays each complete clip directly, at its full imported length. It
doesn't use the showcase controller, crossfade between clips, trim them or apply
foot IK — what you see is exactly what is in the FBX.

| Control | Action |
|---|---|
| Select a row | Play that dance from the start |
| **Play** / **Pause** / Space | Pause or resume |
| **Replay** / R | Play from the start again |
| Timeline | Drag to seek; the preview pauses there |
| Left / Right arrow | Step one frame back or forward |
| Speed (**1x**) | Cycle through 0.25×, 0.5×, 1×, 1.5× and 2× |
| **Camera** | **Front**, **Side**, **Back** or **3/4**; **Follow character**; **Floor grid** (1 m) |
| Right-drag / middle-drag / wheel | Orbit / pan / zoom over the preview |
| F | Reset the view |

**Options** holds the rest:

| Option | What it does |
|---|---|
| **Repeat** | Loop the selected dance. On by default |
| **Auto sequence** | Play every dance through to its end, then the next; after Waltz it wraps to Idle |
| **Travel** / **In place** | Keep the clip's horizontal movement, or hold the dancer on the spot |
| **Prev** / **Next** | Select the previous or next animation |

**Repeat** and **Auto sequence** can't be on at the same time. Selecting a row,
seeking or stepping a frame turns **Auto sequence** off. Seeking backwards gives
the same pose and position as playing forwards to that moment. Keyboard
shortcuts don't work while you are typing in the search field.

**In place** is an inspection aid: it removes horizontal root movement while the
preview plays, but keeps the vertical motion and turns. It doesn't create an
in-place copy of the clip, and holding a travelling dance on the spot can make
the feet appear to slide.

The pool of light follows the dancer across the floor, so travelling dances stay
lit; it doesn't turn with the dancer or rise with jumps.

### Try your own character

1. Import your model as **Humanoid** and check that its Avatar is valid.
2. In the scene Hierarchy, select **Animation Library**.
3. Drag your character's prefab into **Your Character** on the **Dance Library**
   component. This works before or during Play mode.
4. Clear the field to bring back the sample character.

The prefab needs an Animator with a valid Humanoid Avatar; if it doesn't have one,
the library shows a message and keeps the current character. Use a prefab with no
other script driving its Animator or position. A character with different
proportions may not plant its feet or place its hands exactly like the sample
one — check the dances you need on the character you will ship.

## Use the animations on a character

### In your own controller

1. Open the Animator Controller your character uses, or create a new one.
2. Expand an FBX in the Project window and drag its clip into the Animator window
   to create a state.
3. Connect the states with your own parameters and transitions — for example
   **Idle → Salsa** on a trigger, and back to **Idle** when your game decides the
   dance should end.
4. Assign the controller to your character's Animator and decide who owns its
   movement — see [Root motion](#root-motion-and-foot-contact).

Every clip loops on its own, so a dance state keeps dancing until a transition
leaves it. Each loop is seamless with itself; a transition between two different
dances is a blend you author, and its timing and duration are yours to tune.
Blends, masks and layers can all change foot contact — check them on your
character.

### The showcase controller

`Animations/dance_animations_controller.controller` is a demonstration, not a
gameplay controller. It has **no parameters**: assign it to a Humanoid
character's Animator and press Play. It starts in `idle` and runs through the
dances on exit time with crossfades of 0.25 to 1.55 seconds:

`idle → bollywood_dance → waltz → salsa → walk_and_dance → breakdance → cabbage_patch → casual_dance → twist → elvis_style → egyptian_style → lambada → macarena`

Its transitions leave most dances before the end of their loop, and it stays on
`macarena` once it gets there. Use your own controller for gameplay start and
stop conditions.

## Root motion and foot contact

The clips are imported with the root's rotation and height **baked into the
pose**, and its horizontal position **not baked**. That means:

- with **Apply Root Motion** on, the Animator moves the GameObject along each
  dance's path — and because every path closes, it ends each loop where it began;
- with **Apply Root Motion** off, the character dances on the spot.

A closed path is not a stationary one: Lambada, Waltz, Macarena, Salsa and
Walk & Dance all travel or turn during the loop. Leave room for that in your
scene.

Let one system own the character's movement. If your controller handles root
motion in `OnAnimatorMove`, follow its policy and don't also move the same root
from another component. Extra root movement, gravity, foot IK or body constraints
all change the poses; test without them first.

Foot contact is authored into the clips and was checked on the included character
at unit scale, standing at Y = 0. Retargeting to another body, masking and blends
between different dances can change it.

## Render pipelines

The animations work in every render pipeline. The sample scene, its studio
materials and the sample character's materials are URP; Built-in and HDRP
versions are not supplied, and your own character needs materials for your
project's pipeline.

Your existing URP pipeline is fine for the sample, as long as it allows additional
lights and their shadows: the studio uses four real-time spotlights, of which one
casts shadows, plus a reflection probe and a local volume. For the look it was set
up with, you can assign `Samples/Settings/SamplePipeline.asset` in
**Project Settings → Graphics** and check the pipeline override for the active
**Quality** level, which takes precedence. This is optional and changes how your
whole project renders; importing the package or playing the sample never changes
your pipeline or project settings by itself.

## Sample scripts

The scripts in `Samples/Scripts/`, in the `DevEloop.DanceAnimationsPack.Samples`
namespace and assembly, exist only for the sample scene. The animations and the
showcase controller need none of them.

| Script | What it does |
|---|---|
| `DanceLibrary` | Full-clip playback through a PlayableGraph, Repeat, Auto sequence, Travel / In place, and swapping in your character |
| `DancePanel` | The library interface: search, list, playback controls, timeline, Camera and Options menus (IMGUI) |
| `DanceOrbitCamera` | Orbit, pan, zoom, the camera presets and Follow character |
| `DanceStudioLighting` | Moves the pool of light with the active character |

`DanceLibrary` owns the active character's Animator while it is enabled: it clears
the assigned controller and turns root motion on for the preview, and restores the
sample character's controller, root-motion and culling settings when it is
disabled. Don't assign a gameplay controller or another graph to the same Animator
while the preview runs — integrate the clips in a separate scene. These scripts
are sample utilities, not a production character-controller API.

## Upgrading from 1.x

Version 2.0.0 refines every dance and the idle into seamless loops with closed
paths and corrected foot contact, and adds the interactive library and the URP
studio.

1. Back up your project first.
2. Four files were renamed. Update any code or tooling that finds them by path or
   name:

   | 1.x | 2.0.0 |
   |---|---|
   | `Idlle.fbx` | `Idle.fbx` |
   | `lambada.fbx` | `Lambada.fbx` |
   | `IndianDance.fbx` | `BollywoodDance.fbx` |
   | `Walk&Dance.fbx` | `WalkAndDance.fbx` |

3. The assets keep their GUIDs, so Animator states and other references made in
   Unity keep working. Keep the supplied `.meta` files if you move the files.
4. Several durations changed — some dances lost a quiet ending, some gained a
   closing step. Review any transitions or animation events that depend on fixed
   timings.

## Troubleshooting

| Symptom | Check |
|---|---|
| The sample character or studio is pink | Use URP and check the pipeline set in **Graphics** and **Quality**. Import the whole `Character/` and `Samples/` folders |
| Your character doesn't animate | Its Animator needs a valid Humanoid Avatar, and no other component should drive it |
| A dance switches before it ends | That is the showcase controller's exit-time transitions. The library plays complete clips; your own controller decides when to leave a dance |
| The character drifts or moves twice | Who owns root motion — **Apply Root Motion**, `OnAnimatorMove` and any movement script shouldn't all move the same root |
| Feet slide on another character | The Avatar mapping, scale and proportions, blends between dances, and any IK. The sample character is the reference |
| Your controller disappears during the preview | The library owns its Animator while enabled. Integrate in a separate scene |
| Keyboard shortcuts don't respond | Leave the search field and click into the Game view |

## Skills for AI coding assistants

Five skills ship inside the package, under
`Assets/DevEloop/DanceAnimationsPack/AI/Skills/`. Each is a plain `SKILL.md`
that describes one part of the pack in the terms an assistant needs to act on it
— the real file and clip names, durations and settings rather than plausible
guesses.

<div class="table-scroll" markdown="1">

| Skill | Covers |
|---|---|
| `dance-animations-setup-and-overview` | Requirements, package layout, the clip catalogue |
| `dance-animations-preview-clips` | Library playback, seeking, looping and camera controls |
| `dance-animations-use-custom-character` | Humanoid requirements and swapping in your character |
| `dance-animations-integrate-animator` | Gameplay controllers, transitions and root-motion ownership |
| `dance-animations-configure-studio` | URP materials, studio lighting and the sample settings |

</div>

Point your assistant at that folder, or copy the skills to wherever it reads them
from. Importing the package doesn't install them anywhere. They are ordinary
Markdown, depend on no particular tool, and make no runtime AI connection or data
collection.

## Support

Questions, bug reports and suggestions are welcome. Include the package version,
your **Unity** and **URP versions**, the clip name, your character's Avatar type,
any Console message and the steps to reproduce.

<dev.eloop@outlook.com>
