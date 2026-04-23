# GridWars Clone — Love2D Game Specification

> A beginner-friendly, step-by-step guide to building a GridWars / Geometry Wars–style twin-stick arena shooter in [LÖVE 2D](https://love2d.org/) (version 11.x).

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Folder Structure](#2-folder-structure)
3. [Love2D Fundamentals Recap](#3-love2d-fundamentals-recap)
4. [Game States](#4-game-states)
5. [The Background Grid](#5-the-background-grid)
6. [The Player Ship](#6-the-player-ship)
7. [Shooting System](#7-shooting-system)
8. [Enemy Types](#8-enemy-types)
9. [Black Holes](#9-black-holes)
10. [Collision Detection](#10-collision-detection)
11. [Power-Up System](#11-power-up-system)
12. [Bomb (Smart Bomb)](#12-bomb-smart-bomb)
13. [Scoring & Multiplier](#13-scoring--multiplier)
14. [Lives System](#14-lives-system)
15. [Difficulty Scaling](#15-difficulty-scaling)
16. [Particle Effects & Visual Polish](#16-particle-effects--visual-polish)
17. [Sound & Music](#17-sound--music)
18. [HUD (Heads-Up Display)](#18-hud-heads-up-display)
19. [Controls](#19-controls)
20. [Implementation Roadmap](#20-implementation-roadmap)

---

## 1. Project Overview

GridWars is a single-screen twin-stick arena shooter. The player pilots a small geometric ship inside a neon-lit grid. Waves of differently behaving vector enemies spawn from the edges and from spawn points; the player must survive as long as possible while racking up points.

**Core gameplay loop:**
1. Player moves and shoots in any direction.
2. Enemies spawn and chase / orbit / swarm the player.
3. Killing enemies earns points and occasionally spawns power-ups.
4. Score multiplier grows as kills chain together.
5. Black holes appear, sucking in enemies — shooting them is risky but lucrative.
6. A limited number of smart bombs clear the screen at the cost of your multiplier.
7. Player dies on contact with any enemy or hazard. They respawn with a brief shield.
8. Game ends when all lives are gone.

**Why Love2D?** Love2D gives you a fast 2D rendering pipeline, a simple game-loop, and built-in math helpers — perfect for this kind of particle-heavy arcade game.

---

## 2. Folder Structure

```
gridwars/
├── main.lua               -- Entry point (love.load, love.update, love.draw)
├── conf.lua               -- Window / game config
├── src/
│   ├── states/
│   │   ├── menu.lua       -- Main menu state
│   │   ├── game.lua       -- Core gameplay state
│   │   └── gameover.lua   -- Game-over / high-score state
│   ├── entities/
│   │   ├── player.lua     -- Player ship
│   │   ├── bullet.lua     -- Player bullets
│   │   ├── enemy.lua      -- Base enemy + all types
│   │   ├── blackhole.lua  -- Black hole entity
│   │   └── powerup.lua    -- Power-up pickups
│   ├── systems/
│   │   ├── spawner.lua    -- Enemy / black-hole spawn logic
│   │   ├── particles.lua  -- Particle emitters
│   │   ├── grid.lua       -- Background grid mesh + distortion
│   │   └── hud.lua        -- HUD rendering
│   └── utils/
│       ├── vector.lua     -- 2D vector math helpers
│       ├── pool.lua       -- Object pool (performance)
│       └── collision.lua  -- Circle vs circle, AABB helpers
├── assets/
│   ├── sounds/            -- .ogg / .wav files
│   └── fonts/             -- .ttf fonts (optional)
└── libs/
    └── hump/              -- Optional: HUMP library for camera/state management
```

> **Tip for beginners:** Build one file at a time. Start with `main.lua`, get something on screen, then split into the files above as complexity grows.

---

## 3. Love2D Fundamentals Recap

Every Love2D game uses three key callbacks:

```lua
function love.load()
    -- Called once at startup. Initialize everything here.
end

function love.update(dt)
    -- Called every frame. `dt` is seconds since last frame (~0.016 at 60 fps).
    -- Move things, check collisions, run AI here.
end

function love.draw()
    -- Called every frame after update. Render everything here.
    -- Never do game logic here.
end
```

**Coordinate system:** (0, 0) is the top-left corner. X increases to the right, Y increases downward.

**conf.lua** sets the window size:

```lua
function love.conf(t)
    t.window.title  = "GridWars"
    t.window.width  = 1280
    t.window.height = 720
    t.window.vsync  = 1
end
```

---

## 4. Game States

Use a simple state machine to switch between menu, gameplay, and game-over screens.

```lua
-- main.lua
local States = {
    menu     = require("src/states/menu"),
    game     = require("src/states/game"),
    gameover = require("src/states/gameover"),
}
local currentState = States.menu

function love.load()
    currentState:enter()
end

function love.update(dt)
    local next = currentState:update(dt)
    if next then
        currentState:exit()
        currentState = States[next]
        currentState:enter()
    end
end

function love.draw()
    currentState:draw()
end
```

Each state module exposes `enter()`, `exit()`, `update(dt)`, and `draw()`. `update()` returns a string like `"game"` or `nil` to trigger transitions.

---

## 5. The Background Grid

The grid is one of GridWars' most iconic visual features. It warps and ripples in response to the player's movement and nearby explosions.

### 5.1 Data Structure

Represent the grid as a 2D array of **points** (vertices), each with a current position and a rest position.

```lua
-- src/systems/grid.lua
local Grid = {}

local COLS = 40      -- number of vertical lines
local ROWS = 23      -- number of horizontal lines
local points = {}    -- points[row][col] = {x, y, vx, vy}

function Grid.init(screenW, screenH)
    local spacingX = screenW / (COLS - 1)
    local spacingY = screenH / (ROWS - 1)
    for r = 1, ROWS do
        points[r] = {}
        for c = 1, COLS do
            points[r][c] = {
                x  = (c-1) * spacingX,
                y  = (r-1) * spacingY,
                rx = (c-1) * spacingX,  -- rest position X
                ry = (r-1) * spacingY,  -- rest position Y
                vx = 0, vy = 0
            }
        end
    end
end
```

### 5.2 Spring Physics

Each grid point behaves like a spring — it snaps back to its rest position. When you push a point away (via an explosion or black hole), it oscillates back.

```lua
local STIFFNESS = 0.28   -- how hard the spring pulls back
local DAMPING   = 0.85   -- how quickly oscillation dies out
local SPREAD    = 0.20   -- how much neighboring points are affected

function Grid.update(dt)
    -- Apply spring force to every point
    for r = 1, ROWS do
        for c = 1, COLS do
            local p = points[r][c]
            local ax = -STIFFNESS * (p.x - p.rx)
            local ay = -STIFFNESS * (p.y - p.ry)
            p.vx = (p.vx + ax) * DAMPING
            p.vy = (p.vy + ay) * DAMPING
            p.x  = p.x + p.vx * dt * 60
            p.y  = p.y + p.vy * dt * 60
        end
    end
    -- Spread displacement to neighbors (propagation wave)
    -- (simplified — pass a fraction of displacement to left/right/up/down neighbors)
end
```

### 5.3 Pushing the Grid

Call `Grid.push(worldX, worldY, force)` from explosions, bullet hits, and black holes:

```lua
function Grid.push(wx, wy, force)
    for r = 1, ROWS do
        for c = 1, COLS do
            local p = points[r][c]
            local dx = p.rx - wx
            local dy = p.ry - wy
            local dist2 = dx*dx + dy*dy
            if dist2 < force*force then
                local dist = math.sqrt(dist2)
                local strength = (force - dist) / force * 8
                p.vx = p.vx + (dx / dist) * strength
                p.vy = p.vy + (dy / dist) * strength
            end
        end
    end
end
```

### 5.4 Drawing the Grid

Draw each row of points as a connected line strip, then each column.

```lua
function Grid.draw()
    love.graphics.setColor(0.1, 0.2, 0.5, 0.6)
    love.graphics.setLineWidth(1)
    for r = 1, ROWS do
        for c = 1, COLS - 1 do
            local a, b = points[r][c], points[r][c+1]
            love.graphics.line(a.x, a.y, b.x, b.y)
        end
    end
    for c = 1, COLS do
        for r = 1, ROWS - 1 do
            local a, b = points[r][c], points[r+1][c]
            love.graphics.line(a.x, a.y, b.x, b.y)
        end
    end
end
```

---

## 6. The Player Ship

### 6.1 Data

```lua
-- src/entities/player.lua
local Player = {}

function Player.new()
    return {
        x = love.graphics.getWidth()  / 2,
        y = love.graphics.getHeight() / 2,
        vx = 0, vy = 0,
        angle = 0,              -- facing direction (radians)
        speed = 320,            -- pixels/sec
        friction = 0.88,        -- velocity decay per frame
        radius = 10,            -- collision circle
        lives = 3,
        invincible = false,
        invincibleTimer = 0,
        shootCooldown = 0,
        shootRate = 0.08,       -- seconds between shots
        frontCannons = 2,       -- upgradeable (2–4)
        shotSpeed = 600,        -- upgradeable
        hasSideShots = false,
        hasBounceShots = false,
        hasShield = false,
        shieldTimer = 0,
        bombs = 3,
    }
end
```

### 6.2 Movement

The player moves with WASD (or arrow keys). Velocity accumulates and decays via friction, giving a satisfying floaty feel.

```lua
function Player.update(p, dt)
    local mx, my = 0, 0
    if love.keyboard.isDown("w", "up")    then my = my - 1 end
    if love.keyboard.isDown("s", "down")  then my = my + 1 end
    if love.keyboard.isDown("a", "left")  then mx = mx - 1 end
    if love.keyboard.isDown("d", "right") then mx = mx + 1 end

    -- Normalize diagonal movement
    local len = math.sqrt(mx*mx + my*my)
    if len > 0 then mx = mx/len; my = my/len end

    p.vx = (p.vx + mx * p.speed * dt)
    p.vy = (p.vy + my * p.speed * dt)
    p.vx = p.vx * p.friction
    p.vy = p.vy * p.friction

    p.x = math.max(p.radius, math.min(love.graphics.getWidth()  - p.radius, p.x + p.vx * dt))
    p.y = math.max(p.radius, math.min(love.graphics.getHeight() - p.radius, p.y + p.vy * dt))

    -- Aim: mouse cursor position
    local mx2, my2 = love.mouse.getPosition()
    p.angle = math.atan2(my2 - p.y, mx2 - p.x)

    -- Invincibility countdown after death
    if p.invincible then
        p.invincibleTimer = p.invincibleTimer - dt
        if p.invincibleTimer <= 0 then p.invincible = false end
    end

    p.shootCooldown = math.max(0, p.shootCooldown - dt)
end
```

### 6.3 Drawing the Ship

Draw as a small triangle pointing toward the aim angle, with a neon glow effect.

```lua
function Player.draw(p)
    if p.invincible and math.floor(p.invincibleTimer * 10) % 2 == 0 then
        return  -- blink when invincible
    end
    love.graphics.push()
    love.graphics.translate(p.x, p.y)
    love.graphics.rotate(p.angle)

    -- Outer glow
    love.graphics.setColor(0.2, 0.6, 1.0, 0.3)
    love.graphics.polygon("fill", -14, -10, 16, 0, -14, 10)

    -- Main ship
    love.graphics.setColor(0.4, 0.8, 1.0, 1.0)
    love.graphics.setLineWidth(2)
    love.graphics.polygon("line", -14, -10, 16, 0, -14, 10)

    love.graphics.pop()
end
```

---

## 7. Shooting System

### 7.1 Bullet Data

```lua
-- src/entities/bullet.lua
function Bullet.new(x, y, angle, speed)
    return {
        x = x, y = y,
        vx = math.cos(angle) * speed,
        vy = math.sin(angle) * speed,
        radius = 3,
        alive = true,
        lifetime = 1.2,   -- seconds
    }
end
```

### 7.2 Firing

The player fires automatically while the mouse button is held. With `frontCannons = 2`, two bullets are spawned side by side. At 3 or 4 cannons, add extra spread angles.

```lua
function Player.shoot(p, bullets)
    if p.shootCooldown > 0 then return end
    if not love.mouse.isDown(1) then return end
    p.shootCooldown = p.shootRate

    local offsets = {-6, 6}  -- side offset for 2 cannons
    for _, offset in ipairs(offsets) do
        local ox = -math.sin(p.angle) * offset
        local oy =  math.cos(p.angle) * offset
        table.insert(bullets, Bullet.new(p.x + ox, p.y + oy, p.angle, p.shotSpeed))
    end

    -- Side shots power-up: fire perpendicular bullets too
    if p.hasSideShots then
        table.insert(bullets, Bullet.new(p.x, p.y, p.angle + math.pi/2, p.shotSpeed))
        table.insert(bullets, Bullet.new(p.x, p.y, p.angle - math.pi/2, p.shotSpeed))
    end

    Grid.push(p.x, p.y, 30)  -- tiny grid ripple on shoot
end
```

### 7.3 Bullet Update

```lua
function Bullet.update(b, dt)
    b.x = b.x + b.vx * dt
    b.y = b.y + b.vy * dt
    b.lifetime = b.lifetime - dt

    -- Bounce shots reflect off walls
    if b.bounces then
        if b.x < 0 or b.x > love.graphics.getWidth()  then b.vx = -b.vx end
        if b.y < 0 or b.y > love.graphics.getHeight() then b.vy = -b.vy end
    else
        -- Normal bullets die when they leave the screen
        if b.x < 0 or b.x > love.graphics.getWidth()
        or b.y < 0 or b.y > love.graphics.getHeight() then
            b.alive = false
        end
    end

    if b.lifetime <= 0 then b.alive = false end
end
```

---

## 8. Enemy Types

All enemies share a base structure: position, velocity, radius, health, points value, and a `behaviorType`. Their behavior is updated each frame.

```lua
-- src/entities/enemy.lua
function Enemy.new(type, x, y)
    local templates = {
        chaser   = { radius=8,  hp=1, points=50,  color={0.1,1.0,0.2},  speed=90  },
        diamond  = { radius=10, hp=1, points=100, color={0.7,0.2,1.0},  speed=70  },
        wanderer = { radius=12, hp=1, points=200, color={1.0,0.4,0.1},  speed=50  },
        snake    = { radius=7,  hp=1, points=150, color={0.2,0.8,0.8},  speed=110 },
        -- (snake requires a "head" entity followed by a chain of "segment" entities)
    }
    local t = templates[type]
    return {
        x=x, y=y, vx=0, vy=0,
        type    = type,
        radius  = t.radius,
        hp      = t.hp,
        points  = t.points,
        color   = t.color,
        speed   = t.speed,
        alive   = true,
        angle   = math.random() * math.pi * 2,
    }
end
```

### 8.1 Chaser (Green Squares)

Moves directly toward the player at a constant speed. The simplest enemy.

```lua
-- In enemy update loop:
if e.type == "chaser" then
    local dx = player.x - e.x
    local dy = player.y - e.y
    local dist = math.sqrt(dx*dx + dy*dy)
    if dist > 0 then
        e.vx = (dx/dist) * e.speed
        e.vy = (dy/dist) * e.speed
    end
end
```

> **Note:** When the player shoots toward a green square, it briefly becomes semi-immune to black hole gravity. Implement this by tracking a `shotAtTimer` on the enemy.

### 8.2 Diamond / Cluster (Purple Diamonds)

These form swarms. Each diamond steers toward the player but also slightly toward its nearest sibling (flocking). Use a simple steering approach:

```lua
if e.type == "diamond" then
    -- 1. Seek player
    local toPlayerX = player.x - e.x
    local toPlayerY = player.y - e.y
    local norm = math.sqrt(toPlayerX^2 + toPlayerY^2)
    -- 2. Cohesion: steer toward centroid of nearby diamonds
    -- (iterate nearby enemies, average their positions)
    -- Blend the two vectors and normalize to e.speed
end
```

### 8.3 Wanderer (Red Circles / Grid Disturbers)

Moves in a random, winding path. When it passes near grid points, it pushes them hard — creating visible grid distortion. It does NOT actively pursue the player.

```lua
if e.type == "wanderer" then
    e.angle = e.angle + (math.random() - 0.5) * 3 * dt
    e.vx = math.cos(e.angle) * e.speed
    e.vy = math.sin(e.angle) * e.speed
    Grid.push(e.x, e.y, 60)  -- strong grid distortion
end
```

### 8.4 Snake

A snake is a head entity followed by N segment entities. Each segment follows the position the head (or previous segment) was at a fixed number of frames ago. Store a position history ring buffer on the head.

The snake can only be damaged by shooting its head. Shooting the body does nothing.

```lua
-- Head stores last N positions
e.history = {}  -- { {x,y}, {x,y}, ... }
-- Each segment reads history[segmentIndex * SEGMENT_SPACING]
```

### 8.5 Blue Spheres (Evaders)

Move away from the player and are NOT affected by black hole gravity. They dodge bullets by predicting trajectory.

```lua
if e.type == "sphere" then
    local dx = e.x - player.x
    local dy = e.y - player.y
    local dist = math.sqrt(dx*dx + dy*dy)
    e.vx = (dx/dist) * e.speed
    e.vy = (dy/dist) * e.speed
end
```

---

## 9. Black Holes

Black holes are the most strategically interesting element. They appear spontaneously during gameplay and grow as they consume enemies.

### 9.1 Data

```lua
-- src/entities/blackhole.lua
function BlackHole.new(x, y)
    return {
        x=x, y=y,
        radius       = 20,      -- visual/gravity radius
        pullRadius   = 160,     -- how far it pulls things
        hp           = 30,      -- takes this many bullet hits to destroy
        enemiesEaten = 0,       -- counter for scoring
        alive        = true,
        spawnTimer   = 0,       -- grace period before it starts pulling
        growRate     = 0.5,     -- grows per enemy eaten
    }
end
```

### 9.2 Gravity Pull

Every frame, iterate all enemies and the player. If they are within `pullRadius`, apply force toward the black hole center.

```lua
function BlackHole.update(bh, dt, enemies, player, bullets)
    -- Pull enemies
    for _, e in ipairs(enemies) do
        if e.alive and not e.gravityImmune then
            local dx = bh.x - e.x
            local dy = bh.y - e.y
            local dist2 = dx*dx + dy*dy
            if dist2 < bh.pullRadius * bh.pullRadius then
                local dist = math.sqrt(dist2)
                local force = 4000 / (dist2 + 1)  -- inverse square gravity
                e.vx = e.vx + (dx/dist) * force * dt
                e.vy = e.vy + (dy/dist) * force * dt
            end
            -- Eat enemy if too close
            if dist2 < bh.radius * bh.radius then
                e.alive = false
                bh.enemiesEaten = bh.enemiesEaten + 1
                bh.radius = bh.radius + bh.growRate
            end
        end
    end

    -- Pull player (weaker, or implement optional mechanic)
    -- Pull bullets into orbit

    -- Distort grid
    Grid.push(bh.x, bh.y, -bh.pullRadius * 0.5)  -- negative = pull inward

    -- Black hole shrinks when shot
    -- (handled in collision: bullet vs blackhole reduces bh.hp and bh.radius)
end
```

### 9.3 Scoring When Destroyed

When the player shoots a black hole down to zero HP, award points based on the quadratic formula:
`points = (150 + 2.5 * N * (N + 1)) * multiplier`
where N is `enemiesEaten`. This is the "farming" mechanic — eating more enemies before killing it yields exponentially more points.

### 9.4 Explosion on Death

When a black hole is destroyed, push the grid outward massively and spawn a burst of particles.

```lua
function BlackHole.explode(bh)
    Grid.push(bh.x, bh.y, 200)
    Particles.burst(bh.x, bh.y, 80, {1.0, 0.5, 0.0})
    bh.alive = false
end
```

> A maximum of **4 black holes** exist on screen at once.

---

## 10. Collision Detection

Use circle vs. circle collision for everything (simple and fast):

```lua
-- src/utils/collision.lua
function circleCircle(ax, ay, ar, bx, by, br)
    local dx = ax - bx
    local dy = ay - by
    return (dx*dx + dy*dy) < (ar + br)^2
end
```

### Resolution Order (per frame)

1. **Bullets vs Enemies** — bullet dies, enemy loses HP; if HP reaches 0, enemy dies and awards points.
2. **Bullets vs Black Holes** — bullet dies, black hole loses HP.
3. **Enemies vs Player** — if not invincible, player dies (see §14).
4. **Player vs Power-Ups** — pickup collected.
5. **Player vs Black Hole** — player dies (black holes are deadly).

```lua
-- Typical collision loop in game.lua update():
for i = #bullets, 1, -1 do
    local b = bullets[i]
    for j = #enemies, 1, -1 do
        local e = enemies[j]
        if e.alive and b.alive and circleCircle(b.x,b.y,b.radius, e.x,e.y,e.radius) then
            b.alive = false
            e.hp = e.hp - 1
            if e.hp <= 0 then
                killEnemy(e)
            end
            Grid.push(e.x, e.y, 40)
        end
    end
end
```

---

## 11. Power-Up System

Power-ups spawn when the player crosses certain score thresholds. They float in place and disappear after ~20 seconds if not collected.

### Power-Up Types

| ID | Effect | Duration |
|----|--------|----------|
| `extra_life` | +1 life | Instant |
| `extra_bomb` | +1 bomb | Instant |
| `side_shots` | Fire left/right simultaneously | 20 sec |
| `bounce_shots` | Bullets bounce off walls | 20 sec |
| `extra_cannon` | Adds a front cannon (max 4) | Permanent (lost on death) |
| `shot_speed` | Faster bullets | Permanent (lost on death) |
| `shield` | Temporary collision immunity | 15 sec |

```lua
-- src/entities/powerup.lua
function PowerUp.new(type, x, y)
    return {
        x=x, y=y,
        type     = type,
        radius   = 12,
        alive    = true,
        lifetime = 20,
        bobTimer = 0,  -- for visual bobbing animation
    }
end

function PowerUp.update(p, dt)
    p.lifetime = p.lifetime - dt
    p.bobTimer = p.bobTimer + dt
    if p.lifetime <= 0 then p.alive = false end
end

function PowerUp.draw(p)
    local bob = math.sin(p.bobTimer * 3) * 4  -- gentle up-down bob
    -- Draw distinct shape per type (diamond, star, circle, etc.)
    love.graphics.setColor(...)
    love.graphics.draw(p.x, p.y + bob)
end
```

---

## 12. Bomb (Smart Bomb)

The player starts with 3 bombs. Pressing `Space` (or right-click) detonates one.

**Effects:**
- All enemies on screen are destroyed instantly (no points awarded).
- Score multiplier resets to x1.
- A massive shockwave pushes the grid outward.
- Large particle burst fills the screen.

```lua
function Game.useBomb(state)
    if state.player.bombs <= 0 then return end
    state.player.bombs = state.player.bombs - 1
    state.multiplier = 1

    for _, e in ipairs(state.enemies) do
        e.alive = false
    end
    for _, bh in ipairs(state.blackHoles) do
        bh.alive = false  -- or just push them away
    end

    Grid.push(love.graphics.getWidth()/2, love.graphics.getHeight()/2, 600)
    Particles.screenBurst()
    -- Play big boom sound
end
```

---

## 13. Scoring & Multiplier

### Score on Kill

Each enemy has a base `points` value. Multiply by the current `multiplier`:
`awarded = enemy.points * state.multiplier`

### Multiplier Growth

The multiplier starts at x1 and increases after you reach certain kill-chain thresholds:
- 10 kills without dying or bombing → x2
- 20 more kills → x3
- ...and so on.

Track a `killChain` counter. Reset it and the multiplier to x1 on death or bomb use.

```lua
state.killChain = state.killChain + 1
if state.killChain >= nextThreshold then
    state.multiplier = state.multiplier + 1
    state.nextThreshold = state.nextThreshold + 20  -- threshold grows
    -- Spawn visual "x2!" popup text
end
```

### Score Thresholds for Power-Up Spawns

Define a table of score thresholds. When the player's score crosses one, spawn a power-up:

```lua
local powerUpThresholds = {5000, 15000, 30000, 50000, 75000, 110000, ...}
```

---

## 14. Lives System

The player starts with 3 lives. On death:

1. Trigger a large particle explosion at the death location.
2. Push the grid hard outward.
3. Remove all timed power-ups (side shots, bounce shots, shield).
4. Reduce `frontCannons` by 1 (minimum 2) and `shotSpeed` upgrades by 1.
5. Reset multiplier to x1, kill chain to 0.
6. Respawn the player at the screen center with 2 seconds of invincibility (blinking effect).
7. Decrement `lives`. If `lives == 0`, transition to `gameover` state.

```lua
function Player.die(p)
    Particles.burst(p.x, p.y, 120, {1.0, 0.6, 0.1})
    Grid.push(p.x, p.y, 300)
    p.hasSideShots  = false
    p.hasBounceShots = false
    p.hasShield     = false
    p.frontCannons  = math.max(2, p.frontCannons - 1)
    p.x = love.graphics.getWidth()  / 2
    p.y = love.graphics.getHeight() / 2
    p.vx, p.vy = 0, 0
    p.invincible     = true
    p.invincibleTimer = 2.0
    p.lives = p.lives - 1
end
```

---

## 15. Difficulty Scaling

Difficulty increases purely through score (not time). As the score rises, the spawner becomes more aggressive.

```lua
-- src/systems/spawner.lua
function Spawner.getDifficulty(score)
    return math.min(10, 1 + math.floor(score / 20000))
end

function Spawner.update(state, dt)
    local diff = Spawner.getDifficulty(state.score)

    state.spawnTimer = state.spawnTimer - dt
    if state.spawnTimer <= 0 then
        state.spawnTimer = math.max(0.3, 2.0 - diff * 0.15)  -- faster spawns

        -- Choose enemy type weighted by difficulty
        local roll = math.random()
        if diff < 3 then
            spawnEnemy("chaser", state)
        elseif roll < 0.5 then
            spawnEnemy("chaser", state)
        elseif roll < 0.75 then
            spawnEnemy("diamond", state)
        else
            spawnEnemy("wanderer", state)
        end
    end

    -- Bulk spawns at high difficulty
    if diff >= 6 and state.bulkTimer <= 0 then
        state.bulkTimer = 8.0
        for i = 1, 10 + diff * 2 do
            spawnEnemy("chaser", state)
        end
    end

    -- Black hole spawns
    state.blackHoleTimer = state.blackHoleTimer - dt
    if state.blackHoleTimer <= 0 and #state.blackHoles < 4 then
        state.blackHoleTimer = 15 - diff
        spawnBlackHole(state)
    end
end
```

Enemies also **speed up** with difficulty:
`actualSpeed = baseSpeed * (1 + diff * 0.08)`

---

## 16. Particle Effects & Visual Polish

Particles make the game feel alive. Use Love2D's built-in `love.graphics.newParticleSystem` or a custom lightweight system.

### Explosion Burst

```lua
-- src/systems/particles.lua
function Particles.burst(x, y, count, color)
    for i = 1, count do
        local angle = math.random() * math.pi * 2
        local speed = math.random(80, 400)
        table.insert(particles, {
            x=x, y=y,
            vx = math.cos(angle) * speed,
            vy = math.sin(angle) * speed,
            life = math.random(0.3, 0.9),
            maxLife = 1.0,
            r=color[1], g=color[2], b=color[3],
            size = math.random(2, 6),
        })
    end
end

function Particles.update(dt)
    for i = #particles, 1, -1 do
        local p = particles[i]
        p.x    = p.x + p.vx * dt
        p.y    = p.y + p.vy * dt
        p.vx   = p.vx * 0.95
        p.vy   = p.vy * 0.95
        p.life = p.life - dt
        if p.life <= 0 then table.remove(particles, i) end
    end
end

function Particles.draw()
    for _, p in ipairs(particles) do
        local alpha = p.life / p.maxLife
        love.graphics.setColor(p.r, p.g, p.b, alpha)
        love.graphics.circle("fill", p.x, p.y, p.size * alpha)
    end
end
```

### Bloom / Glow Effect

Love2D doesn't have built-in bloom but you can fake it:
1. Draw glowing objects twice: once at full color, once at ~30% alpha with a larger radius.
2. Alternatively, use a canvas + blur shader (see Love2D wiki shader examples).

### Screen Flash on Death

```lua
state.flashTimer = 0.15  -- seconds of white flash

-- In draw:
if state.flashTimer > 0 then
    local alpha = state.flashTimer / 0.15
    love.graphics.setColor(1, 1, 1, alpha * 0.6)
    love.graphics.rectangle("fill", 0, 0, W, H)
end
```

---

## 17. Sound & Music

### Sound Effects (`.ogg` recommended)

| Event | File |
|-------|------|
| Shoot | `shoot.ogg` — short, punchy blip |
| Enemy death | `explode_small.ogg` |
| Player death | `explode_big.ogg` |
| Black hole spawn | `blackhole_spawn.ogg` |
| Black hole explode | `blackhole_explode.ogg` |
| Power-up pickup | `pickup.ogg` |
| Bomb | `bomb.ogg` — deep bass boom |
| Multiplier up | `multiplier.ogg` — short ascending tone |

```lua
-- Load in love.load:
sounds = {
    shoot   = love.audio.newSource("assets/sounds/shoot.ogg", "static"),
    explode = love.audio.newSource("assets/sounds/explode_small.ogg", "static"),
    -- ...
}

-- Play:
love.audio.play(sounds.shoot)
```

Use `"static"` for short SFX and `"stream"` for music.

### Music

A single looping electronic track (`music.ogg`) started in `love.load()`:

```lua
bgm = love.audio.newSource("assets/sounds/music.ogg", "stream")
bgm:setLooping(true)
bgm:setVolume(0.6)
love.audio.play(bgm)
```

---

## 18. HUD (Heads-Up Display)

Draw the HUD last, on top of everything.

```lua
-- src/systems/hud.lua
function HUD.draw(state)
    love.graphics.setFont(largeFont)

    -- Score (top center)
    love.graphics.setColor(1, 1, 1, 1)
    love.graphics.printf(tostring(state.score), 0, 10, love.graphics.getWidth(), "center")

    -- Multiplier (below score)
    love.graphics.setColor(1, 0.8, 0.1, 1)
    love.graphics.printf("x" .. state.multiplier, 0, 40, love.graphics.getWidth(), "center")

    -- Lives (top left, drawn as small ship icons)
    for i = 1, state.player.lives do
        drawMiniShip(20 + (i-1) * 28, 20)
    end

    -- Bombs (top right, drawn as small circle icons)
    for i = 1, state.player.bombs do
        love.graphics.setColor(1.0, 0.4, 0.1, 1)
        love.graphics.circle("fill", love.graphics.getWidth() - 20 - (i-1)*22, 20, 8)
    end
end
```

---

## 19. Controls

| Action | Keyboard | Mouse / Gamepad |
|--------|----------|-----------------|
| Move | WASD or Arrow Keys | Left stick |
| Aim | Mouse position | Right stick |
| Shoot | Left Mouse Button (hold) | Right trigger |
| Bomb | Space or Right Mouse Button | Left bumper |
| Pause | Escape | Start button |

Implement gamepad support with `love.joystick` API as a stretch goal.

---

## 20. Implementation Roadmap

Follow this order to avoid getting overwhelmed. Each milestone is playable.

### Milestone 1 — Hello Grid (Day 1)
- [ ] Set up `conf.lua` and basic `love.load/update/draw`.
- [ ] Implement `Grid.lua` with spring physics and drawing.
- [ ] Manually call `Grid.push()` on a mouse click to test ripples.

### Milestone 2 — Player Movement (Day 1–2)
- [ ] Create `player.lua` with WASD movement, velocity/friction, and wall clamping.
- [ ] Draw the player ship as a triangle.
- [ ] Rotate ship to face the mouse cursor.

### Milestone 3 — Shooting (Day 2)
- [ ] Create `bullet.lua` with position, velocity, lifetime.
- [ ] Wire up left-click to fire from the player.
- [ ] Remove off-screen bullets.
- [ ] Trigger `Grid.push()` on bullet spawn.

### Milestone 4 — First Enemy (Day 2–3)
- [ ] Create `enemy.lua` with the "chaser" type.
- [ ] Spawn 5 chasers from random screen edges.
- [ ] Implement bullet vs enemy circle collision; kill enemy on hit.
- [ ] Implement enemy vs player collision; player "dies" (just log for now).

### Milestone 5 — Game Loop (Day 3)
- [ ] Add `lives`, `score`, `multiplier`, `bombs`.
- [ ] Implement `Player.die()` with respawn and invincibility.
- [ ] Add particle bursts on enemy and player death.
- [ ] Add HUD (score, lives, bombs).

### Milestone 6 — More Enemies & Spawner (Day 4)
- [ ] Add diamond, wanderer, sphere enemy types.
- [ ] Implement `spawner.lua` with difficulty scaling.
- [ ] Tune speeds and spawn rates.

### Milestone 7 — Black Holes (Day 5)
- [ ] Implement `blackhole.lua` with gravity pull.
- [ ] Enemies get sucked in and eaten.
- [ ] Player bullets damage black holes.
- [ ] Quadratic scoring on black hole death.
- [ ] Black hole grid distortion.

### Milestone 8 — Power-Ups (Day 6)
- [ ] Implement all power-up types.
- [ ] Spawn based on score thresholds.
- [ ] Player collects them on contact.
- [ ] Timed power-ups expire.

### Milestone 9 — Game States (Day 7)
- [ ] Implement menu, game, and game-over states.
- [ ] High-score save/load with `love.filesystem`.
- [ ] Smooth state transitions.

### Milestone 10 — Polish (Day 8+)
- [ ] Add sounds and looping music.
- [ ] Bloom / glow fake effect.
- [ ] Screen flash on death.
- [ ] Pause screen.
- [ ] Gamepad support.
- [ ] Multiple grid visual themes.

---

## Appendix A — Saving the High Score

```lua
-- Save
local data = tostring(highScore)
love.filesystem.write("highscore.txt", data)

-- Load
if love.filesystem.getInfo("highscore.txt") then
    local contents = love.filesystem.read("highscore.txt")
    highScore = tonumber(contents) or 0
end
```

---

## Appendix B — Recommended Libraries

| Library | Use |
|---------|-----|
| [HUMP](https://github.com/vrld/hump) | Game state management, timers, camera |
| [flux](https://github.com/rxi/flux) | Tweening / smooth animations |
| [lume](https://github.com/rxi/lume) | Math utilities (lerp, clamp, etc.) |

None of these are required, but they can save time on boilerplate.

---

*This spec covers everything you need to build a complete, fun GridWars clone in Love2D. Start at Milestone 1, get each piece working, and the game will come together naturally. Good luck!*
