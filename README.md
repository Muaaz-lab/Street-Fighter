<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Pygame Fighting Game – Code Explanation</title>
<style>
body {
    background-color: #0f0f0f;
    color: #eaeaea;
    font-family: Arial, sans-serif;
    padding: 20px;
    line-height: 1.8;
}
h1, h2 {
    color: #00ffcc;
}
.section {
    background: #1c1c1c;
    padding: 15px;
    margin-bottom: 20px;
    border-radius: 10px;
}
pre {
    background: #111;
    padding: 15px;
    border-radius: 8px;
    overflow-x: auto;
}
code {
    color: #00ff99;
}
</style>
</head>
<body>

<h1>🎮 Pygame Fighting Game – Explanation</h1>

<div class="section">
<h2>📌 Overview</h2>
<p>
This project is a simple 2D fighting game prototype built using Python and Pygame.
It demonstrates character health, special moves, hit detection, and real-time input handling.
</p>
</div>

<div class="section">
<h2>👤 Fighter System</h2>
<p>
Each fighter is created using a class that manages position, health, attack damage,
range, current state, and input history.
</p>
</div>

<div class="section">
<h2>🛡️ Health & Damage</h2>
<p>
When a fighter is hit, their health decreases and they enter a temporary hitstun state.
Health bars visually represent remaining health in real time.
</p>
</div>

<div class="section">
<h2>🔥 Special Move (Hadoken)</h2>
<p>
The game uses an input buffer to detect combo moves.
Akuma can perform a Hadoken by pressing Down, Right, and Z in sequence.
</p>
</div>

<div class="section">
<h2>🔁 Game Loop</h2>
<p>
The main loop processes input, updates character states, renders graphics,
and maintains smooth gameplay using a fixed frame rate.
</p>
</div>

<h2>🧾 Python Code</h2>
<pre><code>
[import pygame
import time

# --- Configuration ---
SCREEN_WIDTH = 800
SCREEN_HEIGHT = 400
FPS = 60

# Colors
WHITE = (255, 255, 255)
RED = (200, 0, 0)
GREEN = (0, 200, 0)
BLUE = (0, 0, 255)
BLACK = (0, 0, 0)

class Fighter:
    def __init__(self, name, x, color, stats):
        self.name = name
        self.rect = pygame.Rect(x, 250, 60, 120)
        self.color = color
        self.hp = stats['hp']
        self.max_hp = stats['hp']
        self.range = stats['range']
        self.damage = stats['damage']
        self.state = "IDLE"  # IDLE, ATTACKING, HITSTUN
        self.input_buffer = []
        
    def take_damage(self, amount):
        self.hp -= amount
        self.state = "HITSTUN"
        # Recover from hitstun after 0.3 seconds (300ms)
        self.last_hit_time = pygame.time.get_ticks()

    def update(self):
        # State management: Recover from hitstun
        if self.state == "HITSTUN":
            if pygame.time.get_ticks() - self.last_hit_time > 300:
                self.state = "IDLE"

    def draw(self, surface):
        # Change color if hit
        draw_color = WHITE if self.state == "HITSTUN" else self.color
        pygame.draw.rect(surface, draw_color, self.rect)
        
        # Health Bar Draw Logic
        # Calculate width: (Current / Max) * TotalBarWidth
        health_width = (self.hp / self.max_hp) * 300
        bar_x = 50 if self.name == "Akuma" else 450
        pygame.draw.rect(surface, RED, (bar_x, 30, 300, 20)) # Background
        pygame.draw.rect(surface, GREEN, (bar_x, 30, health_width, 20)) # HP

# --- Main Game Loop ---
pygame.init()
screen = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))
clock = pygame.time.Clock()

# Fighter Stats
# Akuma: High damage, Low Health
# Dhalsim: Long range, Moderate Health
akuma = Fighter("Akuma", 100, RED, {'hp': 80, 'range': 50, 'damage': 20})
dhalsim = Fighter("Dhalsim", 600, BLUE, {'hp': 120, 'range': 150, 'damage': 10})

running = True
while running:
    screen.fill(BLACK)
    now = pygame.time.get_ticks()

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
        
        # --- Input Buffer Logic ---
        if event.type == pygame.KEYDOWN:
            akuma.input_buffer.append({'key': event.key, 'time': now})
            
            # Keep only last 1 second of inputs
            akuma.input_buffer = [i for i in akuma.input_buffer if now - i['time'] < 1000]
            
            # Check for HADOKEN: Down, then Right, then Z
            keys = [i['key'] for i in akuma.input_buffer]
            if len(keys) >= 3:
                if pygame.K_DOWN in keys[-3:] and pygame.K_RIGHT in keys[-2:] and event.key == pygame.K_z:
                    print("🔥 HADOKEN EXECUTED!")
                    # Check Collision
                    if akuma.rect.x + 200 > dhalsim.rect.x: # Simulated projectile range
                        dhalsim.take_damage(akuma.damage)

    # Update and Draw
    akuma.update()
    dhalsim.update()
    akuma.draw(screen)
    dhalsim.draw(screen)

    pygame.display.flip()
    clock.tick(FPS)

pygame.quit()]
</code></pre>

</body>
</html>
