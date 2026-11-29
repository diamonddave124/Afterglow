# AFTERGLOW — Vision & Engineering Changelog

## 1. Your Vision for AFTERGLOW

AFTERGLOW is designed to feel like a **real, hypnotic object glowing in a dark room**—something you can enjoy on your phone and lose track of time watching.

- **Hyper-realistic molten wax & oil:** Inspired by your real lava lamp (captured in `IMG_3486.mov`, which also inspired the **Sundown** preset), the wax should look and behave like one continuous, translucent, heavy paraffin material submerged in thick mineral oil—never like rigid CG spheres or shiny plastic.
- **Calm, alive idle presence:** When left alone, the lamp should feel serene, unhurried, and organic—rising in smooth columns from the glowing heater base, stretching into slender hourglass necks, pinching off cleanly (leaving behind tiny baby droplets), softening into pillowy oblate domes as they drift upward, and slowly cooling and settling back down.
- **Tactile thick-oil interaction:**
  - A **gentle swipe** should feel like pushing your finger through thick, velvety oil.
  - A **quick flick** should leave a **lingering swirling current** that continues moving the oil and influencing the wax after you lift your finger.
  - **Wax should behave like heavy molten wax—not rubber balls:** Rather than hurling entire blobs across the bottle, a fast flick should shear, bend, and stretch the heavy main mass while peeling off smaller glowing lobes and droplets that ride the swirling current before drifting back and coalescing.
- **Preserved studio craft:** All existing capabilities—the 8-lamp preset collection (including **Sundown**'s opening rising-plume sequence and **Bonus Stage**'s 16-bit arcade aesthetic), custom bottle tracing, artwork decals, camera orbit/zoom, audio, saved library/export/import, and Ambient Mode—remain fully intact.

---

## 2. Summary of Changes & Why Each Was Made

### A. Molten Wax Optics & Close-Up Realism

| Change | Why It Was Made |
| --- | --- |
| **Intense underlit bulb luminescence & belly crescent (`FS`, `uMat < 1.5`)** | In your real lamp video, every wax blob—even cool orange ones near the top—has a bright, glowing bulb-colored crescent on its downward-facing underside. Adding an explicit upward-lit `under` / `crescent` term illuminated by the heater base immediately replaced the flat matte look with real backlit warmth. |
| **Translucent silhouette rim (`sssRim`) & satin wax finish** | Real molten paraffin is translucent: edges glow brighter where light passes through less wax, and the upper surface has a soft waxy satin sheen rather than a sharp plastic specular dot. Replacing hard white glints with view-dependent subsurface edge glow and soft wax-tinted sheen made close-ups read as glowing liquid wax. |
| **Sundown palette & gradient alignment (`uStyle == 1`)** | Tuned Sundown's vertical color transition to match your real lamp: radiant lemon-gold near the heater, luminous amber through the middle, and deep glowing sunset red-orange toward the cap, while keeping **Bonus Stage** (`uStyle == 2`) crisp 5-band cel-shaded. |
| **1-step Newton isosurface projection & finer balanced/high grid (`waxMesh`, `waxGrid`)** | Surface-net extraction averages edge crossings inside voxels, which can show faint faceting up close. Projecting each extracted vertex onto the exact `SDF = 0` surface along the trilinear gradient (and bumping grid resolution from `31/38` to `34/42`) eliminated close-up stepping while keeping background Web Worker extraction fast. |
| **Subtle internal wax mottling** | Added a very faint (`~2.2%`) slow 3D density variation so close-up wax surfaces feel naturally hand-poured rather than uniformly shaded. |

### B. Luminous Oil, Currents & Micro-Beads

| Change | Why It Was Made |
| --- | --- |
| **Suspended golden pinpoint micro-beads (`bubbleMesh`, `FS`, `uMat < 7.5`)** | Your real lamp video shows dozens of tiny, glowing golden pinpoint droplets suspended throughout the oil. Adding 68 ultra-fine streamline-tracing micro-beads (separate from the user's `Fine bubbles` slider, and omitted on Bonus Stage) makes both calm thermal convection and swirling flick vortices immediately visible inside the glass. |
| **Luminous heater band & silky oil current shimmer (`FS`, `uMat < 2.5`)** | Added a brighter glowing bulb band right above the base and subtle, velocity-driven oil shimmer ribbons (`uOilFlow`) so the oil reads as a lit, refractive medium that visibly responds when stirred. |
| **Meniscus slosh ripple & crisp rim (`VS`, `FS`, `uMat < 5.5`)** | Added a subtle radial slosh ripple driven by fluid surface activity and a brighter glass-contact highlight so the top oil surface looks alive when disturbed. |

### C. Hyper-Realistic Wax Motion & Pinch-Off Physics

| Change | Why It Was Made |
| --- | --- |
| **Hydrodynamic oblate flattening (`shapeBlob`)** | In your video, freely rising blobs flatten slightly into soft, pillowy oblate domes due to drag on their leading face, whereas blobs tethered to the basal pool stretch into tall teardrops. Decoupling free-rise flattening from tethered-neck elongation reproduces both silhouettes naturally. |
| **Smoother catenoid hourglass necks (`depositNeck`)** | Adjusted the neck profile exponent (`side^1.65`) so rising plumes taper smoothly into slender filaments before separating, preserving and elevating Sundown's opening sequence. |
| **Plateau-Rayleigh baby droplets on pinch-off (`updateBonds`)** | At `00:32–00:35` in your video, a snapping basal neck leaves behind a tiny glowing satellite orb. Spawning a small baby droplet at the midpoint when a long wet basal neck breaks recreates this signature real-world phenomenon. |
| **Viscoelastic surface-tension recoil (`wobble` / `wobbleV`)** | Real molten wax settles with a heavy, damped surface-tension rebound when a neck snaps or two drops touch. Adding a heavily damped harmonic oscillator to blob elongation gives separations and contacts a soft, weighted liquid feel. |
| **Serene, unhurried idle drift (`integrate`)** | Replaced constant-speed same-direction orbiting with slower, multi-harmonic per-blob drift and gentle handedness so the lamp feels calm, non-repetitive, and alive when left alone. |
| **Zero rubber-ball wall bounce (`shapeBlob`)** | Removed rebound restitution at the floor, liquid surface, and glass wall so wax cushions softly, flattens slightly, and glides tangentially along the curved glass. |

### D. Tactile Oil Flicks & Heavy-Wax Shear (Iterated From Direct Flinging)

| Change | Why It Was Made |
| --- | --- |
| **Cylindrical swirl torque & release carry-through (`makeOilField`, `stir`, `release`)** | Straight screen-plane swipes previously hit the opposite glass wall and died out within ~1 second. Adding camera-invariant azimuthal swirl torque and a flick release carry-through lets the oil wrap naturally around the inside of the glass bottle. |
| **Two-timescale fluid persistence & clean decay (`advance`, `preserveVortices`)** | Lowered bulk drag (`0.36 + 0.34 * viscosity`) while tapering vorticity confinement at low curl speeds so a quick flick leaves a rich swirling current for 5–7+ seconds, then cleanly settles all the way to zero for calm idle power efficiency. |
| **Heavy-wax shear & lobe peeling instead of hurling whole blobs (`stir`, `release`, `split`, `integrate`)** | An earlier iteration launched entire blobs across the bottle too aggressively, making them feel like hurled balls rather than heavy wax. Reworked coupling so large masses have strong viscous inertia (`(coreUnit / r)^1.25`), resist sudden launch, bend/stretch dramatically along the flick direction, and peel off smaller glowing lobes connected by stretching necks that stream out into the swirling oil while the main body slowly rolls and recovers. |
| **3D blob-aware ray picking (`pickFrame`)** | Ray picking checks wax blobs before falling back to the oil midpoint so dragging or slicing through a visible blob interacts accurately at that blob's 3D depth from any camera angle. |
| **Speed-sensitive thick-oil stir audio (`makeSound`)** | Modulated the bandpass filter frequency and decay tail with swipe speed so slow drags sound deep and velvety while fast flicks carry a soft liquid swirl tail. |
