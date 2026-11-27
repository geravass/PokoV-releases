# Poko View

**A fast, modern image browser and organizer for Windows, built for artists.**

Poko View lets you browse the folders on your PC, organize your images with tags, and open them in a clean viewer, including the formats artists actually work with, like **PSD** and **CLIP** (Clip Studio Paint) files.

Think of it as a mix of [Eagle](https://eagle.cool) and [XnView](https://www.xnview.com): a visual library, a reference board, and a quick file viewer in one lightweight app.

> **Status:** beta (`v0.15.2-beta`). Things work, but expect rough edges and frequent changes.

---

## Why Poko View?

Most image viewers don't understand art files. Most asset managers are heavy and want you to import everything into a private library. Poko View is different:

- It works **directly with your real folders**. No forced import, no locked-in library.
- It reads **PSD and CLIP files natively**, so you can see your work without opening Photoshop or Clip Studio.
- It's built with **Tauri + Rust**, so it stays small and fast.

---

## Features

### Browse and view
- Folder explorer to navigate your whole PC
- Thumbnail gallery with fast loading and thumbnail caching
- Image viewer with zoom
- Supported formats: **JPEG, PNG, GIF, PSD, CLIP, PUR**

### Organize
- **Tags** for your images, with search across your whole library
- Eagle-style filters: by tag, folder, shape and format
- Include or exclude tags (click to include, right-click to exclude)
- Folder cards that show a mosaic of thumbnails, with a customizable folder color
- Right-click context menu with file operations: copy, move, delete
- Custom "Copy to…" and "Move to…" panel with a folder tree
- NSFW protection: mark images as NSFW and blur them with a toggle

### Edit
- **Universal image editor:** crop, tone, brightness, contrast and saturation
- **Instagram tab:** 1080 px frames, blurred or solid-color backgrounds, watermark and carousel support
- **Animation editor:** build a GIF or MP4 from the steps of an illustration
- Copies are saved as new files by default, so your originals stay safe

### Desktop
- Set any image as your wallpaper, with a live monitor preview, 6 fit modes, and per-monitor settings
- Frameless window with a custom title bar

---

## Tech stack

| Part | Technology |
|------|------------|
| App shell | [Tauri](https://tauri.app) |
| Backend | Rust (PSD / CLIP / PUR readers, thumbnail cache, file operations) |
| Frontend | Svelte 5 + JavaScript |

---

## Download

Grab the latest installer from the [Releases](../../releases) page, run it, and you're ready to go.

**Requirements:** Windows 10 or 11.

---

## Roadmap

- [ ] Smoother image zoom (optional smooth / pixel toggle)
- [ ] Pinterest board integration
- [ ] More editor and animation tools
- [ ] Performance improvements for very large libraries

---

## Made by

**Carlos (Geravass)**, freelance digital illustrator.

---

## License

License

Poko View is free to use, but not open source.

Copyright © 2026 Carlos (Geravass). All rights reserved.

You may download, install and use Poko View for free, for personal and commercial work. You may not sell it, redistribute it, modify it, decompile it or reverse engineer it. Please share the link to this page instead of the file.

The software is provided "as is", without warranty of any kind. Use it at your own risk, and keep backups of your files.
