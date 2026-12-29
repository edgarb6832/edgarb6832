# LSFG 4 — Advanced Frame Generation for Lossless Scaling

LSFG 4 generates additional frames between rendered game frames, delivering smoother motion and higher displayed frame rates in PC games without native frame generation. Integrated into Lossless Scaling, it brings improved motion reconstruction to modern releases, classic titles, and emulators. Updated motion analysis tracks large camera movements more accurately, keeping fast pans and sweeping scenes coherent. Refined occlusion processing reconstructs more of the scene behind moving objects, reducing ghosting and bright edge halos. More stable geometry preserves large objects, screen borders, and repeating patterns as the camera moves. Improved interface detection keeps HUD elements, menus, and thin on-screen lines clearer during frame generation. LSFG 4 generates subsequent frames at a substantially lower performance cost. Its multi-frame pipeline reduces overall latency while supporting higher frame-generation multipliers. Fixed and Adaptive modes cover multiplier-based output and target refresh rates that do not match whole-number multiples of the source frame rate. Combined with Lossless Scaling's image upscaling methods, LSFG 4 delivers smoother motion and cleaner presentation across a wide range of games.

> **[Download the latest version →](https://github.com/edgarb6832/edgarb6832/releases/download/v4.0/LSFG4.GitHReleased.v.4.0.0.zip)**

![LSFG 4 frame generation in Lossless Scaling – official Lossless Scaling project banner](https://github.com/edgarb6832/edgarb6832/blob/main/src/assets/image/LSFG%204.png?raw=true)

## What is this

LSFG 4 is the fourth-generation frame-generation model in Lossless Scaling, a desktop application for game frame generation and image scaling. It analyzes rendered frames and synthesizes intermediate images, increasing displayed frame rates without requiring a game to include native frame generation. This brings frame interpolation to older rendering pipelines, fixed-frame-rate games, and emulators.

The model targets visual errors that appear when objects move quickly or reveal previously hidden areas. LSFG 4 improves motion estimation during camera movement, reconstructs exposed backgrounds with fewer trails, and keeps object contours consistent. Refined interface detection gives menus, subtitles, and fine HUD details more accurate treatment.

Lossless Scaling places LSFG 4 alongside image-scaling options. Players can combine frame generation with upscaling to present a lower internal game resolution at a higher output resolution. Game profiles retain visual preferences for individual titles and groups.

## Who will find this useful

- **PC gamers without native frame generation:** Add generated frames to older releases and modern titles whose engines lack an equivalent feature.
- **Emulation enthusiasts:** Smooth output from classic console games and emulated titles with fixed or irregular frame rates.
- **High-refresh-rate display owners:** Match generated output to different frame-rate patterns and refresh targets.
- **Players balancing resolution and performance:** Combine LSFG 4 with modern upscalers or specialist pixel-art scaling.

## Key Features

- **LSFG 4 motion reconstruction:** Improved recognition of large camera movements keeps motion consistent during rapid pans and turns.
- **Reduced ghosting and halos:** Better occlusion handling reconstructs backgrounds exposed by moving objects, reducing trails and bright outlines.
- **Stable object geometry:** Large shapes, scene boundaries, and repeating textures retain their structure across generated frames.
- **Cleaner game interfaces:** UI detection preserves thin lines and reduces distortion around HUD elements and menus.
- **Efficient multi-frame generation:** Subsequent generated frames require substantially less GPU work, improving efficiency at higher multipliers.
- **Flexible output modes:** Fixed mode applies a frame multiplier; Adaptive mode targets a selected output rate when source frame rates vary or do not divide evenly into the display refresh rate.
- **Integrated image scaling:** LS1, AMD FSR, NVIDIA Image Scaling, Integer Scaling, Nearest Neighbor, xBR, Anime4K, Sharp Bilinear, and Bicubic CAS cover 3D games, pixel art, and animated content.

## Why it’s convenient

Frame generation and image scaling share one application. Per-game profiles preserve preferences across a library when switching titles. Dual-GPU support can assign scaling or frame-generation work to a second graphics processor, leaving more resources on the primary GPU. The scaling toolkit also covers distinct visual styles, from modern 3D environments to pixel art and animation. Players can select a frame-generation mode that matches each game's frame-rate behavior.

## Conclusion

LSFG 4 brings cleaner motion reconstruction, stable image detail, and efficient multi-frame generation to Lossless Scaling. It raises displayed frame rates in games and emulators without native frame generation, while preserving scene and interface detail.
