---
layout: project
title: Level Streaming in C++
description: I developed a dynamic level streaming system for the Bee engine (CMGT Engine) that asynchronously loads and unloads GLTF models based on player proximity and camera frustum culling. I implemented multithreaded loading using std::promise and std::future, created debug visualization tools including a minimap and memory profiler, and optimized the system through performance profiling.
image: /assets/vid/y2b/prev.gif
hide_image: true
hide_meta: true
tags:
  - C++
  - Custom Engine
  - Assets Streaming
  - featured
team_size: Solo
duration: 8 Weeks
contributions:
  - Level streaming system
  - Multithreaded loading
  - Debug tools and profiling
main_category: University Projects
date: 2025-01-27
---

<div style="display: flex; justify-content: center; margin: 1.25rem 0;">
  <video src="/assets/vid/y2b/stream-full-demo.mp4#t=0.1" controls preload="metadata" muted playsinline style="width: min(100%, 900px); border-radius: 6px;"></video>
</div>

<div class="project-meta" style="margin-bottom: 1rem;">
  {% if page.main_category %}
    <span class="category">{{ page.main_category }}</span>
  {% endif %}
  {% if page.engine %}
    <span><strong>Engine: </strong> {{ page.engine }}</span>
  {% endif %}
  {% if page.platform %}
    <span><strong>Platform: </strong> {{ page.platform }}</span>
  {% endif %}
  {% if page.team_size %}
    <span><strong>Team Size: </strong> {{ page.team_size }}</span>
  {% endif %}
  {% if page.duration %}
    <span><strong>Duration: </strong> {{ page.duration }}</span>
  {% endif %}
  {% if page.date %}
    <span><strong>Date: </strong> {{ page.date | date: "%B %Y" }}</span>
  {% endif %}
</div>

## Overview

An open world is too big to keep in memory all at once. Level streaming solves this by loading the parts of the map near the player and unloading the rest. I built a streaming system for the Bee engine on my own. It loads models in the background, streams them in two different ways, and has tools that show what it is doing. The video above goes through three maps, with the memory graph on the right.

I planned the project in milestones and changed them after feedback from my teachers and peers. I also wrote an article about level streaming for a technical audience: [Level Streaming in Open-World Games]({{ '/posts/LevelStreaming/' | relative_url }}).

## Loading in the background

Loading a big model on the main thread takes too long, so I moved the loading to other threads. I tried three ways, and each one taught me something.

- `std::async` was easy to use and faster than loading one by one, but it makes a new thread for every task. That gets expensive with many models.
- `std::thread` gave me more control, but I had to manage the threads myself, and it did about the same as `std::async`.
- The thread pool that comes with Bee reuses a fixed number of threads. I had to change it a little so it could return results, and after that it was the best option.

In a test with 24 buildings, each with 2 high-detail models, loading one by one took about 30 seconds, `std::async` took about 7 seconds and the thread pool took about 3 seconds.

Here is how it works. Every model is sent to the pool as a job. I keep the results in a list, and every frame I check which jobs are done and add those models to the scene. I also noticed that the texture of a model was loading on the main thread when the model was added. I moved it into the same job, which saved about 400 ms in my test.

<div style="display: flex; flex-wrap: wrap; gap: 1rem; margin: 1.5rem 0;">
  <figure style="flex: 1 1 320px; margin: 0;">
    <video src="/assets/vid/y2b/stream-load-normal.mp4#t=0.1" controls preload="metadata" muted playsinline style="width: 100%; border-radius: 6px;"></video>
    <figcaption><em>Normal loading</em></figcaption>
  </figure>
  <figure style="flex: 1 1 320px; margin: 0;">
    <video src="/assets/vid/y2b/stream-load-async.mp4#t=0.1" controls preload="metadata" muted playsinline style="width: 100%; border-radius: 6px;"></video>
    <figcaption><em>Loading on the thread pool</em></figcaption>
  </figure>
</div>

<figure style="margin: 1.5rem 0;">
  <video src="/assets/vid/y2b/stream-async-load.mp4#t=0.1" controls preload="metadata" muted playsinline style="width: 100%; max-width: 800px; border-radius: 6px;"></video>
  <figcaption><em> This is an older method, the map loads in the background. When model is loaded it comes first, then the rest.</em></figcaption>
</figure>

## Streaming

I made two streaming methods, so you can pick the one that fits your game. With proximity bounds, models load when they are close to the player. With frustum culling, models load when they are inside the camera view and unload when they are not. The models sit on a grid, and every frame the system goes through them, checks the distance or the view, and loads or unloads what it needs.

For the frustum culling, I read how it works and built it myself: the planes of the camera view are tested against the bounding volume of each model.

<div style="display: flex; flex-wrap: wrap; gap: 1rem; margin: 1.5rem 0;">
  <figure style="flex: 1 1 320px; margin: 0;">
    <video src="/assets/vid/y2b/stream-proximity.mp4#t=0.1" controls preload="metadata" muted playsinline style="width: 100%; border-radius: 6px;"></video>
    <figcaption><em>Proximity bounds</em></figcaption>
  </figure>
  <figure style="flex: 1 1 320px; margin: 0;">
    <video src="/assets/vid/y2b/stream-frustum-culling.mp4#t=0.1" controls preload="metadata" muted playsinline style="width: 100%; border-radius: 6px;"></video>
    <figcaption><em>Frustum culling</em></figcaption>
  </figure>
</div>

## Memory

For me, the main point of streaming is memory, so unloading matters as much as loading. When a model is unloaded, it is removed from the scene and from the resource manager, so it does not stay in memory. In one test, loading everything used about 4.7 GB of memory. After streaming unloaded the models I did not need, it went down to about 0.7 GB.

## Debug tools

A streaming system is hard to judge when you cannot see it work. Because of this I added two tools.

The first is a minimap. My first version was a top-down view of the map in the corner that followed the camera. A friend told me it was not clear and strange to see another projection on the screen, so I replaced it with a real minimap. The camera has a minimap tag. When the engine draws a frame, it shrinks the viewport, draws the minimap camera, and then sets the viewport back to normal.

The second is a memory profiler. It shows the private memory of the process, and you can see it go up and down as models load and unload.

<div style="display: flex; flex-wrap: wrap; gap: 1rem; margin: 1.5rem 0;">
  <figure style="flex: 1 1 320px; margin: 0;">
    <video src="/assets/vid/y2b/stream-minimap-v1.mp4#t=0.1" controls preload="metadata" muted playsinline style="width: 100%; border-radius: 6px;"></video>
    <figcaption><em>First version of the minimap</em></figcaption>
  </figure>
  <figure style="flex: 1 1 240px; margin: 0;">
    <video src="/assets/vid/y2b/new-minimap.mp4#t=0.1" controls preload="metadata" muted playsinline style="width: 100%; border-radius: 6px;"></video>
    <figcaption><em>Final minimap, drawn by a second camera</em></figcaption>
  </figure>
</div>

<figure style="margin: 1.5rem 0;">
  <video src="/assets/vid/y2b/stream-memory-profiler.mp4#t=0.1" controls preload="metadata" muted playsinline style="width: 100%; max-width: 800px; border-radius: 6px;"></video>
  <figcaption><em>The memory profiler while models stream in and out</em></figcaption>
</figure>

## Importing a map

To test streaming, I needed a map. At first I used a text file with one model path per line, which works for small maps. For bigger ones, I made it possible to load a map from one GLTF file that contains other GLTFs. For example, a scene made in Blender. The loader reads the objects in the file and saves the path, the transform and the bounding box of each model. Because of this, I can place a map at any position and load it at any time, and I can have several maps in the same world. The only rule is that the GLTFs of the map must be in the same folder as the map.

<div style="display: flex; flex-wrap: wrap; gap: 1rem; margin: 1.5rem 0;">
  <figure style="flex: 1 1 320px; margin: 0;">
    <img src="/assets/img/y2b/stream-blender-map.webp" alt="A map in Blender made of many separate models" loading="lazy" style="width: 100%; border-radius: 6px;">
    <figcaption><em>A map in Blender, made of many separate models</em></figcaption>
  </figure>
  <figure style="flex: 1 1 320px; margin: 0;">
    <img src="/assets/img/y2b/stream-three-maps.webp" alt="Three maps loaded in the same world" loading="lazy" style="width: 100%; border-radius: 6px;">
    <figcaption><em>Three maps in the same world</em></figcaption>
  </figure>
</div>

I wanted the system to be easy to use in other projects. You create a `StreamLevel`, load a map with `LoadFromGLTF`, call `LoadMultipleModelThreadPool` once, and call `Update` every frame.

## Stress test

To find the limits, I made a map of 16 by 16 models, 256 in total, from low-poly to very detailed. It showed me that loading everything at the start is a bad idea, so now I only load the parts that can be streamed first.

<div style="display: flex; flex-wrap: wrap; gap: 1rem; margin: 1.5rem 0;">
  <figure style="flex: 1 1 320px; margin: 0;">
    <img src="/assets/img/y2b/stream-16x16-map.webp" alt="The 16 by 16 stress test map" loading="lazy" style="width: 100%; border-radius: 6px;">
    <figcaption><em>The 16 by 16 map</em></figcaption>
  </figure>
  <figure style="flex: 1 1 320px; margin: 0;">
    <video src="/assets/vid/y2b/stream-stress-16x16.mp4#t=0.1" controls preload="metadata" muted playsinline style="width: 100%; border-radius: 6px;"></video>
    <figcaption><em>Loading the whole 16 by 16 map</em></figcaption>
  </figure>
</div>

## What I learned

- Profile before you optimize. While profiling I found two things that caused lag spikes. The engine's inspector kept all the console text in one big list of strings, and a debug draw of the grid in ImGui was very heavy. I fixed the first and removed the second.
- For many small jobs, a thread pool is better than a new thread for each task. Doing the texture work inside the same job helped too. Moving OpenGL calls to other threads is hard, and it is the next thing I would try.
- Streaming is about unloading as much as loading. Memory is the thing you protect.
- A working system is not worth much if nobody can see it work. The minimap and the memory profiler made it clear.
- A simple API makes a system easier for other people to use and to understand.
