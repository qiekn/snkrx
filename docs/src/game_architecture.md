# Game Architecture

This document is a high-level reading guide for how SNKRX is built. It intentionally skips small gameplay details and focuses on the design patterns that create the game's feel: state flow, update/draw ownership, UI layout, camera shake, hit feedback, transitions, and rendering effects.

## 1. The Big Picture

SNKRX uses LÖVE as a low-level runtime, but most game structure is implemented in this repo.

The startup path is:

```text
main.lua
  love.run()
    engine/init.lua
      engine_run(config)
        setup window, graphics, input, random, trigger, camera
        init()
        return per-frame loop function
```

The per-frame loop in `engine/init.lua` does four main things:

```text
poll events
step fixed updates
draw current frame
sleep briefly
```

Project-level logic lives behind three global functions in `main.lua`:

```text
init()       creates global game state and enters the main menu
update(dt)  forwards update to the active state
draw()      draws through the shared canvas pipeline
```

So the project looks like normal LÖVE from the outside, but internally it uses its own engine layer.

## 2. State Flow

The game has a global state machine called `Main` in `engine/game/state.lua`.

Important states are:

```text
MainMenu   main menu and demo scene
BuyScreen  shop, party, items, run preparation
Arena      active combat
Media      promotional/media screen
```

The usual flow is:

```text
MainMenu
  arena run button
    load saved run
    main:add(BuyScreen("buy_screen"))
    main:go_to("buy_screen", ...)

BuyScreen
  go button
    main:add(Arena("arena"))
    main:go_to("arena", ...)

Arena
  victory/transition
    save run progress
    main:add(BuyScreen("buy_screen"))
    main:go_to("buy_screen", next level, ...)
```

`Main:update(dt)` only updates active states, plus states marked as persistent. `Main:draw()` works the same way. This gives the game a simple scene system without needing a separate framework.

## 3. Groups and Layers

Most screens split objects into groups. A typical scene owns groups like:

```text
floor      background/floor objects
main       gameplay objects, often with physics
post_main  overlays above gameplay
effects    particles and visual effects
ui         screen-space UI
```

The core type is `Group` in `engine/game/group.lua`. A group:

- stores objects
- updates every object
- draws every object
- removes dead objects
- optionally owns a physics world
- optionally draws through the camera

This is why UI and gameplay feel separate. Gameplay groups use camera transforms; UI groups usually call `:no_camera()` so they stay fixed on the screen.

## 4. GameObject: The Common Base

Most visible things implement `GameObject` from `engine/game/gameobject.lua`.

Every `GameObject` gets:

```text
x, y, r, sx, sy
t         Trigger timeline
springs   named spring values
flashes   named flash booleans
hfx       combined hit feedback helper
spring    common one-off scale spring
```

This is one of the most important design choices in the project. Instead of each object reinventing timing, animation, hit flash, and bounce, every object starts with those tools.

## 5. Drawing: Simple Primitives, Strong Composition

LÖVE gives basic drawing commands: rectangles, circles, lines, images, text, canvases, shaders, transforms, stencil masks. SNKRX builds its look by composing these pieces.

The wrapper in `engine/graphics/graphics.lua` adds convenience functions like:

```text
graphics.rectangle(...)
graphics.circle(...)
graphics.push(...)
graphics.pop()
graphics.draw_with_mask(...)
graphics.draw_intersection(...)
```

These are still basic drawing operations. The richer result comes from:

- consistent centered drawing helpers
- transform stacks for squash/stretch/rotation
- color ramps
- canvases
- shaders
- stencil masks
- small animated values from springs and tweens

This is similar in spirit to raylib. The framework gives simple operations; the game builds a rendering vocabulary on top.

At the GPU level, OpenGL/Vulkan ultimately draw triangles and shade fragments. LÖVE hides that level. SNKRX sits one layer above LÖVE and says: "draw a centered rounded rectangle, draw a masked starfield, draw a canvas with a shadow shader."

## 6. Canvas Pipeline

The shared draw pipeline is in `shared.lua`.

It renders several offscreen canvases first:

```text
star_canvas        moving background stars
background_canvas  checker/grid background and gradient
main_canvas        actual game screen
shadow_canvas      shader-derived shadow copy of main_canvas
```

Then it composites them:

```text
background_canvas
shadow_canvas, offset slightly
main_canvas
```

That simple extra shadow pass gives the whole scene a chunky, readable, layered look. It is not magic in the renderer; it is an offscreen texture drawn again with a shader and offset.

## 7. Camera Shake

Camera shake is implemented in `engine/graphics/camera.lua`.

There are two shake styles:

```text
camera:shake(intensity, duration, frequency)
camera:spring_shake(intensity, angle, k, d)
```

`camera:shake` creates shake generators for x and y. Every update, the camera sums their current amplitudes and temporarily offsets its position.

The key detail is that the camera removes the previous shake amount before adding the new one:

```text
camera position -= last shake
camera position += current shake
```

That prevents shake from permanently drifting the camera.

Gameplay code calls it directly:

```text
player hit       camera:shake(4, 0.5)
attack fired     camera:shake(2, 0.5)
explosion        camera:shake(4 to 6, ...)
arena event      camera:shake(4, 0.25)
```

The result feels strong because it is layered with sound, hit flash, object scale springs, and sometimes slow motion.

## 8. Hit Feedback

Hit feedback is centered around `HitFX` in `engine/game/hitfx.lua`.

`HitFX` combines two lower-level systems:

```text
Spring   numeric bounce value
Flash    boolean on/off flash window
```

Objects register named effects:

```lua
self.hfx:add("hit", 1)
```

Then trigger them:

```lua
self.hfx:use("hit", 0.25, 200, 10, 0.1)
```

Draw code reads:

```lua
self.hfx.hit.x  -- spring scale
self.hfx.hit.f  -- currently flashing?
```

Example pattern:

```lua
graphics.push(self.x, self.y, self.r, self.hfx.hit.x, self.hfx.hit.x)
graphics.rectangle(self.x, self.y, self.shape.w, self.shape.h, 2, 2, self.hfx.hit.f and fg[0] or self.color)
graphics.pop()
```

That means a hit can make an object:

- quickly scale up/down
- briefly turn white
- play a sound
- shake the camera
- spawn particles
- slow time

No single part is complex. The feel comes from stacking them at the same moment.

## 9. Springs and Juice

`Spring` in `engine/math/spring.lua` is a small physical simulation:

```text
position x
velocity v
target_x
stiffness k
damping d
```

Calling `spring:pull(amount)` disturbs the value. Over time it returns to the target with a bounce.

The project uses springs everywhere:

- button hover/click bounce
- card selection
- unit hit squash/stretch
- projectile hit feedback
- arena condition text pulsing
- camera spring shake

This is one of the main reasons SNKRX feels responsive. The UI does not just change state; it physically reacts.

## 10. Transitions and Run Start

Screen transitions use `TransitionEffect` in `shared.lua`.

It is a `GameObject` that:

1. starts with radius `rs = 0`
2. tweens a circle outward until it covers the screen
3. runs `transition_action`
4. waits briefly
5. tweens the circle back to zero
6. dies

The important design is that the state switch happens while the transition circle covers the screen. That hides loading/rebuilding the next screen.

For example, "start run" from `MainMenu`:

```text
play UI sounds
spawn TransitionEffect
  when covered:
    load run
    setup gold/passives/units
    add BuyScreen
    go_to BuyScreen
```

This pattern is repeated for restarts, entering arena, returning to shop, and menu transitions.

## 11. UI Layout

There is no retained-mode UI system like HTML, ImGui, or Unity UI. UI is made from game objects.

Buttons, cards, icons, text labels, and tooltips are objects placed at explicit coordinates:

```text
x = gw / 2 + 148
y = 18
```

The virtual game resolution is:

```text
gw = 480
gh = 270
```

The final canvas is scaled to the actual window with `sx` and `sy`. This means UI is authored in a small fixed coordinate system and then scaled up. That is common in pixel-art games.

UI objects live in `Group():no_camera()` groups, so camera movement and shake do not move them unless the code explicitly wants that.

The UI feel comes from the same tools as gameplay:

- `Text` objects with tags like `[wavy_mid, fg]`
- spring bounce on hover/click
- flash colors
- `InfoText` tooltip objects
- `TransitionEffect`
- sounds on hover/confirm

## 12. Effects as Objects

Many effects are just short-lived game objects:

```text
SpawnEffect
HitCircle
HitParticle
AnimationEffect
TransitionEffect
RefreshEffect
HoverCrosshair
```

They update their own timers and draw themselves. When finished, they set `self.dead = true`, and their group removes them.

This gives a simple lifecycle:

```text
create effect into effects group
effect updates/draws for a short time
effect marks itself dead
group removes it
```

That design keeps gameplay code simple. A hit does not need to manage particles for the next second; it just creates effect objects and moves on.

## 13. Why It Works

SNKRX's implementation is not based on a large engine feature. It is based on a small set of reusable patterns:

```text
State machine      controls screens
Groups             own objects and layers
GameObject         gives every object timers/springs/flashes
Trigger            schedules tweens and delayed actions
Spring             makes interactions feel physical
HitFX              standardizes hit flash + scale response
Camera             supports shake and transforms
Canvas             enables post-processing and compositing
Shader             adds full-screen/texture effects
Stencil masks      clip visuals into shapes
Fixed resolution   makes layout predictable
```

If you are reading the code, the best order is:

1. `engine/init.lua` for the loop
2. `engine/game/state.lua` for screen switching
3. `engine/game/group.lua` for object ownership
4. `engine/game/gameobject.lua` for the common object base
5. `shared.lua` for canvases, transitions, common effects, text tags
6. `engine/game/hitfx.lua`, `engine/game/flashes.lua`, `engine/math/spring.lua`
7. `engine/graphics/camera.lua` for shake and transforms
8. `mainmenu.lua`, `buy_screen.lua`, `arena.lua` for real usage

After that, `player.lua` and `enemies.lua` make more sense: they are large, but most of their juice uses the shared vocabulary above.
