# Storyboard and Prompt Templates

## Scene template

### Scene [number] - [title]
- **Location/time:**
- **Characters:**
- **Purpose/mood:**
- **Continuity entering scene:**

#### Shot [number]
- **Shot size/angle:**
- **Composition and screen direction:**
- **Character acting:**
- **Main action:**
- **Secondary motion:**
- **Camera movement:**
- **Lighting/environment:**
- **Dialogue:**
- **Audio:**
- **Duration target:**
- **Ending frame / transition:**

## Standalone image prompt template

```text
Create a single cinematic still frame in a polished stylized 3D anime aesthetic.
Character: [name and stable visual identity].
Appearance: [hair, eyes, outfit, accessories, proportions].
Pose and expression: [specific pose, gaze, emotion, interaction].
Environment: [location, time, weather, props, background].
Composition: [shot size, angle, subject placement, focal point].
Lighting and mood: [light direction, softness, color mood, depth of field].
Continuity: preserve the supplied character reference design, costume, proportions, and established props. Do not redesign the character.
Output: [aspect ratio, target resolution].
```

## Standalone video prompt template

```text
Create a [duration]-second stylized 3D anime clip, [aspect ratio], targeting [frame rate] FPS.
Opening frame: [initial positions, pose, environment, camera framing].
Action beats:
1. [first visible action]
2. [response or interaction]
3. [final action and ending pose]
Character acting: [facial expression, eye movement, gestures, body mechanics].
Camera: [framing and motivated camera movement].
Secondary motion: [hair, clothing, props, steam, foliage, background activity].
Audio direction: [dialogue, ambience, sound effects, optional original music mood].
Continuity constraints: preserve character identity, face, hair, costume, body proportions, props, and environment throughout the clip. Use supplied reference images as the visual source of truth.
Final frame: [clear ending pose or composition].
```

## Timing guidance

- Keep one primary action per short clip.
- Allow time for a readable expression or reaction beat.
- Use longer shots for calm atmosphere and shorter shots for quick comedic reactions.
- Treat requested runtime as a target. Allocate shot durations so the total duration is internally consistent.
