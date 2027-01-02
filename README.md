![Web Motion Adapter — ribbons of light flowing across browser windows and phone screens](assets/wba-skill-banner.png)

# Web Motion Adapter

**The web is your motion design library.**

A ribbon of light follows your cursor across a browser window. Let it slip past the edge of the glass, pick it up on a phone screen, and have it break into a thousand points of light on the downbeat.

On the web, your hand sets the pace. On a timeline, you decide how long the light lingers.

Web Motion Adapter is an agent skill for **Remotion** and **HyperFrames**. It helps a coding agent find a visual technique, understand the code behind it, and give you control over its timing. Jump straight to frame 120, play backward, or start from the beginning. The light should meet the glass in exactly the same place.

## Install for Codex

With [Node.js](https://nodejs.org/) installed, run this in your project directory.

```sh
npx skills add CallesnikovProduction/web-motion-adapter-skill --skill callesnikov-web-motion-adapter -a codex
```

Add `-g` to make the skill available across projects. The [skills CLI](https://github.com/vercel-labs/skills) installs the instructions and source guide. Your project keeps its own choice of engine and dependencies. MCP is optional.

### Give your agent a first shot

> Use $callesnikov-web-motion-adapter to turn a cursor-driven light trail into a four-second Remotion title sequence at 30 fps. Let the trail cross the screen, curl around the first letter, then dissolve into the title. Check the source license and verify that jumping directly to frame 75 gives the same particle positions as playing from the start. Leave rendering to me.

## From interaction to choreography

A good interaction already has a rhythm. A button yields under pressure. A card takes a fraction of a second to catch up with your hand. Keep that small delay when you move the effect to video. It may be the very thing that made you stop scrolling.

| On the web | On the timeline |
| --- | --- |
| A card tilts on hover | A timed approach, a hold, and a spring back to rest |
| A click opens a panel | A cue starts the transition between two known layouts |
| A trail follows the cursor | A path with deliberate changes of speed and direction |
| A shader runs on the browser clock | A time input calculated from the current frame |
| Particles scatter at random | A fixed seed gives each particle a repeatable path |
| A microphone drives a pulse | Measured audio features shape the pulse at each instant |
| A dashboard updates live | A local dataset reveals its story one event at a time |

## What you can create

- **Kinetic typography** — As one word becomes another, let shared letters glide into place while the others scatter.
- **Procedural graphics** — Draw a field of fine lines that bends around a passing silhouette and slowly settles.
- **Spatial compositions** — Move through a gallery of floating windows until one fills the frame.
- **Interface choreography** — Give a dragged card weight, a little resistance, and a satisfying landing.
- **Data visualization** — Follow a request through a network, draw a journey across a map, or reveal the moment two curves cross.
- **Audio-driven visuals** — Let a measured beat fracture a title and the quieter passage draw it back together.
- **Product storytelling** — Follow a task from the first keystroke to the moment a teammate sees it arrive.

## How the skill works

1. **Discover.** Describe the motion you want. The agent checks your existing effects first, then consults the [guide to 21 sources](skills/callesnikov-web-motion-adapter/references/sources.md#choose-by-creative-capability) by creative intent.
2. **Inspect.** Trace the behavior to its source. Check the license, attribution, assets, and dependencies of the individual component.
3. **Adapt.** Keep the geometry, easing, and visual details that give the effect its character. Replace live inputs and browser timers with explicit composition time.
4. **Compose.** Use the native tools of your chosen engine. Keep reusable motion separate from the story, artwork, and data of a particular shot.
5. **Verify.** Compare the same moment after a cold start, a backward seek, and uninterrupted playback. Check that maps, charts, and fonts resolve locally. Leave visual approval and final rendering to the human.

For a product shot, [pick motion for one change](skills/callesnikov-web-motion-adapter/references/ui-motion-picker.md) or [check whether the change reads](skills/callesnikov-web-motion-adapter/references/interaction-review.md).

Read the [full skill](skills/callesnikov-web-motion-adapter/SKILL.md) for the adaptation workflow and verification checks.

---

[Apache License 2.0](LICENSE) covers this skill. Third-party components and assets retain their own licenses.
