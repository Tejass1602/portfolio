# Tejas Jahagirdar — Engineering Portfolio

> **Boot in. Browse the work.**

A pixel-built Linux desktop for exploring electronics and embedded engineering work. Power on, watch systemd come up, log in, then open folders to move through hardware, signals, and software projects.

## Open the workstation

No build step or framework required. Serve the files locally:

```sh
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000). Click once to select a folder; double-click to open it. The boot sequence can be skipped with `?desktop`.

## What is inside

| Directory | Work |
| --- | --- |
| `Hardware/` | GridGuard power metrology and protection; a laser PRF decoder with an optical receiver and STM32 capture. |
| `Signal-Processing/` | P.S.Y.D.U.C.K., a dual-microphone speaker diarization pipeline in MATLAB. |
| `Software/` | A Java building-security system with role-based access control, audit logging, and incident monitoring. |
| `about.md` | Education, experience, tools, and interests. |
| `contact.desktop` | GitHub profile and project repositories. |

The opening sequence uses selected, privacy-scrubbed entries from an EndeavourOS systemd boot journal. Pixel art sprite credit: [Soiree Games](https://soireegames.itch.io/tech-pixelart).

[GitHub profile](https://github.com/Tejass1602)
