---
name: apple-design
description: "Apple's approach to interface design and fluid, physical motion for the web: springs, gesture-driven UI, interruptible transitions, momentum, translucent materials, typography, reduced motion and the foundations behind Apple-style interfaces. From emilkowalski/skills (MIT)."
---

Source: emilkowalski/skills — apple-design (MIT). https://github.com/emilkowalski/skills

How Apple builds interfaces that stop feeling like a computer and start feeling like an extension of you. This knowledge comes from Apple's WWDC design talks — chiefly Designing Fluid Interfaces (WWDC 2018) — distilled and translated into the web platform (CSS, Pointer Events, requestAnimationFrame, spring libraries like Motion/Framer Motion).

The through-line: an interface feels alive when motion starts from the current on-screen value, inherits the user's velocity, projects momentum forward, and can be grabbed and reversed at any instant. Springs are the tool that makes all of this natural, because they are inherently interruptible and velocity-aware.

The Core Idea:
"When we align the interface to the way we think and move, something magical happens — it stops feeling like a computer and starts feeling like a seamless extension of us."
An interface is fluid when it behaves like the physical world: things respond instantly, move continuously, carry momentum, resist at boundaries, and can be redirected mid-motion. Apple frames design as serving four human needs: safety/predictability, understanding, achievement, and joy.

1. Response — kill latency. The moment lag appears, the feeling of directness falls off a cliff. Respond on pointer-down, not on release. Highlight a button the instant it is pressed. Audit debounces, artificial timers, transition waits, and the ~300ms tap delay. Feedback must be continuous during the interaction, not just at the end. For a drag, slider, or drawer, update the UI 1:1 with the pointer the whole way through.
.button:active { transform: scale(0.97); transition: transform 100ms ease-out; }

2. Direct manipulation — 1:1 tracking. When the user drags something, it must stay glued to the finger and respect the grab offset. Use Pointer Events with setPointerCapture so tracking continues outside the element. Track a short velocity/position history from the last few pointermove events.

3. Interruptibility — the single most important principle. Every animation must be interruptible and redirectable at any moment. Never lock out input during a transition. Always animate from the presentation (current) value, never the target value. Avoid CSS transitions and @keyframes for anything gesture-driven. When a gesture reverses, blend velocity rather than hard-cutting. Decompose 2D motion into independent X and Y springs.

4. Behavior over animation — use springs. Apple replaced the physics triplet (mass/stiffness/damping) with two designer-friendly parameters:
- Damping ratio: controls overshoot. 1.0 = critically damped, no bounce. < 1.0 = overshoots. Lower = bouncier.
- Response: how quickly the value reaches the target, in seconds. Lower = snappier. This is not duration.
Defaults: start most UI at damping 1.0. Add bounce (damping ~0.8) only when the gesture itself carried momentum.
Shipped values: move/reposition damping 1.0 response 0.4; rotation damping 0.8 response 0.4; drawer/sheet damping 0.8 response 0.3.
Web mapping (Motion/Framer Motion): bounce + duration maps closely. Safe house style is bounce: 0 springs by default; reserve bounce for momentum-driven physical interactions.
animate(el, { y: 0 }, { type: 'spring', bounce: 0, duration: 0.4 });

5. Velocity handoff. When a gesture ends, the animation must continue at the finger's exact velocity. Pass release velocity as the spring's initial velocity. Some APIs want relative velocity: gestureVelocity / (targetValue - currentValue). Motion takes absolute px/s velocity directly.

6. Momentum projection — animate to where the gesture is going. Don't snap to the nearest boundary from the release point; project the resting position from velocity, then snap to the nearest target to that projected point.
function project(initialVelocity, decelerationRate = 0.998) { return (initialVelocity / 1000) * decelerationRate / (1 - decelerationRate); }
const projectedEndpoint = currentPosition + project(releaseVelocity);
const target = nearestSnapPoint(projectedEndpoint);

7. Spatial consistency — symmetric paths, anchored origins. Enter and exit along the same path. Anchor interactions to their source: set transform-origin to the trigger.

8. Hint in the direction of the gesture. Intermediate motion should telegraph where things are going.

9. Rubber-banding — soft boundaries. At an edge, resist progressively instead of stopping hard.
function rubberband(overshoot, dimension, constant = 0.55) { return (overshoot * dimension * constant) / (dimension + constant * Math.abs(overshoot)); }

10. Gesture design details. Tap: highlight on touch-down, commit on touch-up, add ~10px hysteresis, allow cancel-by-dragging-away and back. Drag/swipe: require a small movement threshold (~10px) before committing, then track 1:1. Detect gestures in parallel from the first move and cancel the losers once intent is clear. Avoid recognizers that only report a final state. Minimize disambiguation delays.

11. Frame-level smoothness. For very fast motion, a subtle blur/stretch encodes speed. Animate only transform and opacity; add will-change only after measuring a shift or dropped frames.

12. Materials & depth — translucency conveys hierarchy. Build nav/toolbars/sheets as translucent layers (backdrop-filter blur + semi-transparent background) with content scrolling underneath. Material weight encodes hierarchy: darker/heavier separates structure, lighter draws attention. Never stack a light translucent surface on another. Bigger surfaces read thicker: stronger blur + deeper shadow. Dim to focus, separate to keep flow. Vibrancy keeps text legible over changing backgrounds: higher contrast, slightly heavier weight, small letter-spacing bump. Scroll edge effects instead of hard dividers. Materialize, don't just fade: animate blur radius and scale together.

13. Multimodal feedback — motion + sound + haptics. Causality: trigger on the actual causal event. Harmony: visual, sound, haptic fire on the same frame. Utility: add feedback only where it earns its place.

14. Reduced motion & accessibility. Reduced motion does not mean no feedback; it means a gentler, non-vestibular equivalent. Respond to prefers-reduced-motion: reduce (replace slides/springs/parallax with short opacity cross-fades, drop elastic/overshoot, keep opacity/color changes), prefers-reduced-transparency: reduce (make translucent surfaces frostier/solid), prefers-contrast: more (near-solid backgrounds with a contrasting border). Avoid full-viewport moving backgrounds, slow looping oscillations near 0.2 Hz, and abrupt brightness jumps.

15. Typography — optical sizing, tracking, leading. Tracking is size-specific: large display text wants negative tracking; small text wants slightly positive tracking. Leading tracks size inversely: tight on large headings, looser on body. Build hierarchy from weight + size + leading as a set. Respect the user's text-size setting: scale layout with rem/em. Default to the platform's system font before a custom face; override only with a reason.
.display { font-size: clamp(2rem, 5vw, 4rem); line-height: 1.05; letter-spacing: -0.02em; font-optical-sizing: auto; }

16. Design foundations — the eight principles: Purpose (decide what not to build), Agency (keep people in control, easy undo), Responsibility (privacy, safety, foresight), Familiarity (build on what people know; consistent behavior), Flexibility (adapt to contexts, devices, abilities), Simplicity — not minimalism (strip the unnecessary; hierarchy and clarity), Craft (every spacing, timing and alignment deliberate), Delight (the result of the other seven, not confetti). Tactical rules: feedback in four kinds (status, completion, warning, error); wayfinding answers where am I, where can I go, what's there, how do I get out; grouping and mapping (proximity implies relationship; place controls near what they affect); direct, specific labels beat safe generic ones.

17. Process. Prototype interactively. Design interaction and visuals together. Test with real people in real context, and review motion with fresh eyes in slow motion.

Quick Reference:
- Default UI spring: damping 1.0, response 0.3–0.4
- Momentum/flick spring: damping ~0.8, response 0.3–0.4
- Gesture to spring velocity: hand off release velocity
- Flick landing point: current + (v/1000)·d/(1−d), d ≈ 0.998
- Interrupt cleanly: start from the live on-screen value
- Decide reverse vs commit: snap to the point nearest the projected endpoint at release
- 1:1 drag: Pointer Events + capture, respect grab offset
- Feedback: on pointer-down, continuous
- Boundary: rubber-band, don't hard-stop
- Translucent chrome: backdrop-filter layer, content scrolls under
- Type tracking: size-specific; tighten large text (-0.02em), body near 0
- Reduced motion: cross-fade, not slide/spring

More examples: https://aiforui.dev/skills/apple-design
