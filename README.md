<img width="2372" height="1080" alt="Screenshot_2026-11-25-18-25-41-12_1b259f5d3df8635a659284002659e857~2" src="https://github.com/user-attachments/assets/8c0c6f23-ab54-45f2-a1a0-7524a73eec47" />
<img width="2372" height="1080" alt="Screenshot_2026-11-25-18-25-41-12_1b259f5d3df8635a659284002659e857~2" src="https://github.com/user-attachments/assets/0c9923c0-5d24-4bbf-94d8-423c1364acbb" />
# --halo-infinite-r7

HaloInfinite-Recomp-Android

Experimental recompilation of *Halo Infinite* for Android ARM64, based on the *PC campaign version*.

> *Project status: private development / early technical test*
> After approximately one year of development, the game can boot, load maps, and run real gameplay in our internal test environment, with a current internal limit of *25 FPS*.
>
> *No public testing will be released until 2027.* At that point, the first external testing phase will open, focused on Adreno devices that have not yet been tested by the team.

This is not an official port, it is not emulation, and it does not include any game files. Users must provide their own original files from the PC campaign version.

---

Project base

This recomp is based exclusively on the *PC campaign version* of Halo Infinite.

This means:

- The Xbox Series X|S version is not used as a base
- The multiplayer version is not used as a base
- There is no Xbox Live support
- There is no matchmaking or online play
- Required files will come from the user's own PC campaign installation
- PC game updates may break compatibility and require new recompilation patches

The current goal is only to get the campaign running locally on Android.

---

Technical overview

Halo Infinite on PC was developed for x86-64 and DirectX 12. This project recompiles the original campaign executable to ARM64 and provides a compatibility layer for Windows and Xbox APIs that do not exist on Android.

Main components:

- *Static recompiler x86-64 → ARM64*
  Ahead-of-time translation of functions from the original executable, with manual patches for timing-sensitive, threading, and memory-related code.
- *Win32/Xbox compatibility layer*
  Partial implementation of filesystem, synchronization, threads, virtual memory, registry, input, and local services.
- *Graphics translation DirectX 12 → Vulkan*
  Conversion of pipelines, descriptors, resource barriers, and shaders. Runtime shader compilation remains the main source of stuttering.
- *Audio subsystem*
  XAudio2 translation to AAudio/OpenSL ES, with software resampling and mixing.
- *Input*
  Bluetooth/USB gamepad support through the Android Input API. Touch controls are in development.

---

Current status
Component	Status
Executable boot	Working in internal environment
Main menu	Working with visual issues
PC campaign	Partially playable in internal tests
Open world	Loads, with severe pop-in
Multiplayer	Out of scope
Xbox Live	Not implemented
Audio	Working with dropouts
Local saves	Experimental
Touch controls	In development
Gamepad	Working
Performance

- *Current internal limit: 25 FPS*
- Internal resolution: *720p dynamic*
- Average stable session: 15-25 minutes with active cooling
- Observed RAM usage: 6.5-8.5 GB
- Thermals: severe throttling without an external cooler

The 25 FPS limit is not arbitrary. Above that value, thread synchronization failures, shader compilation spikes, and memory pressure increase sharply. Unlocking the framerate at this stage causes reproducible crashes when loading large areas.

---

Testing availability

There is currently no public APK, no open beta, and no tester program.

Estimated timeline:

- *2026*: private development, internal stabilization, and crash fixing
- *2027*: first external tests on untested Adreno devices
- *TBD*: possible limited public test, only if stability and performance allow it

The 2027 phase will not be a release. It will be a closed test to collect logs, Adreno driver compatibility data, and thermal behavior on models the team does not physically own.

Until then, any APK circulating under this project's name should be considered fake.

---

Compatibility

Public compatibility has not been defined yet.

Internal tests have been performed on a very limited number of development devices. That does not mean the project works on every phone with the same SoC, as GPU driver, Android version, available RAM, and cooling change the result significantly.

Adreno

Adreno devices will be the first target of external testing in *2027*, precisely because many models remain untested.

That phase aims to validate:

- Adreno 730 and variants
- Adreno 735
- Adreno 740
- Adreno 750
- Adreno 830 and later, depending on availability

Until that phase is complete, no Adreno model should be considered officially supported.

Mali, Xclipse, and others

- *Mali*: not supported at this stage
- *Xclipse*: untested
- *PowerVR / others*: out of scope

Mali support is not ruled out, but it is not part of the first testing phase.

---

Estimated requirements for the 2027 phase

These requirements are preliminary and may change:

- Android 13 or higher
- ARM64
- Compatible Adreno GPU, to be validated
- 12 GB RAM recommended
- 8 GB RAM absolute minimum to boot, with no stability guarantee
- 35 GB free storage
- Original PC campaign files provided by the user
- Active cooling recommended

Meeting these requirements does not guarantee access to testing or full compatibility.

---

Installation

No public installation is available at this stage.

When the 2027 testing phase opens, the planned procedure for accepted testers will be:

1. Install the test APK provided by the team.
2. Grant storage access permission.
3. Select the folder containing the original PC campaign files.
4. Wait for file verification and cache generation.
5. First boot may take several minutes due to shader compilation.

No assets, original executables, keys, or protected content are distributed.

---

Known issues

- Stuttering when entering new areas due to shader compilation
- Incomplete shadows and volumetric lighting
- Late texture loading and pop-in
- Audio desync in cutscenes
- Crashes when switching apps or locking the screen
- Saves incompatible between internal builds
- High battery consumption
- Thermal throttling in sessions longer than 10 minutes without cooling
- Visual issues in UI and menus

---

Roadmap

- [ ] Stabilize the recompiled PC campaign in the internal environment
- [ ] Maintain stable 25 FPS without frequent crashes
- [ ] Reduce shader compilation stuttering
- [ ] Persistent per-device shader cache
- [ ] Reduce RAM usage below 6 GB
- [ ] Prepare logging system for external testers
- [ ] *2027: first tests on untested Adreno devices*
- [ ] Publish a real compatibility table based on 2027 results
- [ ] Evaluate Mali support after the Adreno phase
- [ ] Reach stable 30 FPS only after the base is stable
- [ ] Configurable touch controls

Multiplayer is not part of the current roadmap.

---

Building

Tooling and compatibility layer source may be buildable once the repository opens to contributors. Full builds are not publicly available at this time.

Planned development requirements:

- Android NDK r26 or higher
- CMake 3.28 or higher
- Vulkan SDK
- Python 3.11 for recompilation tools
git clone --recursive <repo>
cd HaloInfinite-Recomp-Android
./scripts/build_android.sh arm64-v8a Release
A full build of the recompiled module can take over an hour and requires at least 32 GB RAM on the development machine.

---

Legal notice

Community project with no affiliation with Microsoft, Xbox Game Studios, or 343 Industries/Halo Studios.

This repository does not contain original source code, assets, or game files. Users must only use legally obtained copies of the PC campaign version.

---

Contributions and issues

Device compatibility issues are not accepted during the private phase.

When the 2027 testing phase opens, every report must include:

- Exact device model
- SoC and Adreno GPU
- Android version and GPU driver
- Total and available RAM
- Full crash log
- Campaign area where the failure occurred
- Approximate temperature and whether external cooling was used

Issues without logs will be closed.

-<img width="1600" height="966" alt="IMG-20261217-WA5518" src="https://github.com/user-attachments/assets/9739ea63-fefe-4485-8613-3db5cf0a7007" />

Performance test device

These screenshots were taken on a *RedMagic 10 Pro* with:

- Root access
- Optimization modules
- CPU/GPU overclock
- External cooling

Even with this setup, performance is *not stable*.

Frame rate varies heavily depending on the area, shader compilation, and thermal state. During gameplay, observed values ranged from severe drops to *7.0 FPS* up to *27.0-29.1 FPS* in lighter moments.

The project has reached *30.0 FPS only in specific moments*, such as the title screen shown in the collage. This does *not* mean 30 FPS stable gameplay.

Current status remains an early technical test with an internal target of 25 FPS. A stock, non-rooted device without overclock or external cooling should expect lower and less stable performance.

---
https://youtu.be/6Lin7ltdEhA?si=S7whdoiZXPPQNp7h


## Gameplay Test Notes

This gameplay looks and performs the way it does because several systems are being tested at the same time. This is not a clean performance test and it is not representative of normal gameplay.

### Background shader compilation

Shaders are being compiled in the background while playing. This consumes CPU and GPU resources and causes stuttering, frame drops, and inconsistent frame times during the session.

This system is being tested to reduce the initial startup time of the game, instead of forcing all shaders to compile before entering the campaign.

### Screen recording overhead

The gameplay was recorded with the device screen recorder. Recording costs approximately **2-3 FPS** on top of the normal performance loss from shader compilation.

### Dynamic shadows test

Low-quality dynamic shadows are currently being tested, but only on some objects. They are not enabled for the whole scene.

Because of this, some objects have no shadows, some have no texture loaded yet, and some appear completely gray. This is expected in the current test build and does not mean those assets are missing from the project.

### Dynamic lighting and dynamic resolution

Dynamic lighting is also being tested in this session.

Dynamic resolution with a light upscale is enabled as well. Internal resolution changes during gameplay to try to maintain performance, which can make the image look softer or less sharp in some moments.

### Frame generation

A custom frame generation system is being developed specifically and exclusively for this recompilation project.

It is still in an early test phase. At the moment, it increases the displayed frame rate and makes the game feel more playable, but it also introduces additional graphical errors and artifacts.

Frame generation will be tested more seriously in future builds, once the game can maintain a stable **30 FPS at all times without it**. The goal is to use frame generation on top of a stable base frame rate, not to hide unstable performance.

For now, frame generation should be considered experimental and not part of the normal performance target.

### Current status

This video shows a stress test with background shader compilation, screen recording, partial dynamic shadows, dynamic lighting, dynamic resolution, and experimental systems active at the same time.

Performance and visual quality in this state are not final.


----

## Project Update and Roadmap

The project will continue. It is not cancelled or abandoned.

I will take a break during **December 2026 and January 2027**. During that time I will only make small performance improvements and focus mainly on **shader loading and compilation**, since that is currently one of the biggest causes of stuttering.

The goal is for the **first public beta release, planned between February and April 2027**, to be as stable as possible.

### Minimum requirements

Current minimum requirement is:

- **Snapdragon 8 Gen 1 or higher**
- **12 GB RAM**

Devices with a lower Snapdragon may be able to open the game, but performance will be worse and it is not recommended or supported.

The Snapdragon 8 Gen 1 was used as a base device in some tests and reached **20-25 FPS at its highest point**. It is not stable yet.

12 GB RAM is currently required because the project uses a large amount of RAM at this stage of development.

### Progress so far

Seven months ago, a few months after starting this project, it was impossible to run it. Now it runs and it is playable in test conditions.

In future updates, I hope the game can reach a **stable 30 FPS**. Only then will I properly add the frame generation system I am developing uniquely and exclusively for this project.

### Please be patient

This is a solo project. I know the subject and I do not depend on AI to do the work for me, but it is still tiring to develop, test, optimize, and document everything alone.

Thank you in advance for your patience and for following the project.

<img width="2372" height="1080" alt="Screenshot_2026-11-22-18-08-47-68_1b259f5d3df8635a659284002659e857~2" src="https://github.com/user-attachments/assets/314972bb-4cb6-4123-8202-fe8183c1f807" />
<img width="2372" height="1080" alt="Screenshot_2026-11-25-18-25-41-12_1b259f5d3df8635a659284002659e857~2" src="https://github.com/user-attachments/assets/8697d194-37d5-4887-997f-f209d62105db" />


### Maximum quality screenshots

![Maximum quality test 1](max-quality-01.jpg)

![Maximum quality test 2](max-quality-02.jpg)

These two screenshots were taken under different conditions from the gameplay test video.

They were captured with:

- Maximum graphics quality
- High resolution
- All shaders already compiled and loaded
- Beta resolution upscaling enabled
- Beta frame generation enabled
- Dynamic resolution enabled

Under these conditions, the game only reaches **15-20 FPS thanks to the beta frame generation system**. Without it, performance at maximum quality and high resolution would be lower.

This configuration currently causes several issues:

- Anti-aliasing errors
- Image noise
- White light appearing in some scenes
- Delayed area loading
- Delayed and cut-off audio

These problems are caused by the current beta frame generation and beta resolution upscaling systems. They are still experimental and not ready for normal gameplay.

Leaving those errors aside, the game looks really good at maximum quality. These screenshots are meant to show the visual potential of the project, not a playable or recommended configuration.

The normal test target remains lower resolution, reduced shadows and lighting, and around 25-29 FPS with shaders already cached.

#### Technical data

| Item | Value |
| --- | --- |
| Device | RedMagic 10 Pro |
| SoC | Snapdragon 8 Elite |
| RAM | 24 GB |
| Android version | Android 16 |
| Root | Yes |
| Optimization modules | Yes |
| Overclock | Yes, CPU/GPU |
| External cooling | Yes |
| Graphics quality | Maximum |
| Internal resolution | Dynamic, varies during gameplay |
| Output resolution | Around 1080p and slightly above, varies due to upscaling |
| Resolution upscaling | Beta, enabled |
| Dynamic resolution | Enabled |
| Frame generation | Beta, enabled, custom for this project |
| Frame rate with frame generation | 15-20 FPS |
| Frame rate without frame generation | Lower than 15-20 FPS |
| Shaders | Fully compiled and cached before capture |
| Background shader compilation | Disabled for these screenshots |
| Dynamic shadows | Enabled, maximum quality test |
| Dynamic lighting | Enabled, maximum quality test |
| Anti-aliasing | Enabled, with visible errors |
| Known issues | Anti-aliasing errors, image noise, white light in some scenes, delayed area loading, delayed and cut-off audio |

-----

últimas imágenes del juego hasta nuevo aviso..........

