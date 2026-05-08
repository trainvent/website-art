# website-art

A personal Hugo website for displaying original artwork and music.

## Structure

```
content/
  gallery/        ← one .md file per artwork
  music/          ← one .md file per track
static/
  images/gallery/ ← put your image files here
  audio/          ← put your audio files (MP3/OGG) here
  css/style.css   ← site stylesheet
layouts/          ← Hugo templates (no external theme needed)
hugo.toml         ← site configuration
```

## Quick start

```bash
# Install Hugo (extended edition recommended)
# https://gohugo.io/installation/

# Preview the site locally
hugo server --buildDrafts

# Build for production
hugo
```

## Adding artwork

```bash
hugo new content gallery/my-painting.md
# Then edit content/gallery/my-painting.md
# Place the image in static/images/gallery/
```

## Adding music

```bash
hugo new content music/my-track.md
# Then edit content/music/my-track.md
# Place the audio file in static/audio/
```
