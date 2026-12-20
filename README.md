# Tape Deck Server

<!-- Project metadata: read by the project tools, hidden when the README is rendered.
**Keywords:** Tape Deck app, music server, self-hosted music, Docker image, GHCR, Python HTTP server, byte ranges, owner and guest passwords, favourites sync, album covers, mutagen tags, Pillow thumbnails, Tailscale Serve, Caddy HTTPS, MIT licence, open source release, GitHub Actions, 20261015
**Status:** Active
**Start Date:** 2026-10-15
**Last Updated:** 2026-12-05
**Context:** @personal
**Repository:** https://github.com/andybateman/tape-deck-server (public)
-->

## Overview

A small, headless, open-source server that lets anyone serve their own music folder to the Tape Deck app, so testers and others can use the app with their own library rather than Andy's. It serves only what the app reads: the catalogue (`library.html` with its `const TRACKS` and `const COVERS` lines), the audio with ranges, covers, the password and the owner's favourites. The web player itself stays in the private Tape Deck repository (Andy, 2026-10-15: app-only server, its own public repo, Docker and a plain script, MIT).

The public README, what people read on GitHub, is [.github/README.md](.github/README.md).

## Goals

- One Python file, standard library plus mutagen and Pillow (optional), run by `uv run` or `python3`.
- A Docker image on GitHub Container Registry, amd64 and arm64, built and released by GitHub Actions on a `v*` tag.
- Safe by default: an owner's password and an optional guest password; a guest never reads or changes the owner's favourites; nothing outside the music folder is served.

## Files

| File | Purpose |
|---|---|
| `tape_deck_server.py` | The server |
| `tests/test_server.py` | Its checks, against generated tones and two tiny embedded Ogg files (`tests/ogg_fixtures.py`), as the app makes its requests |
| `Dockerfile`, `compose.yaml`, `requirements.txt` | The image and how to run it |
| `.github/README.md` | The public README |
| `.github/workflows/ci.yml` | Tests (Python 3.10 and 3.13, with and without the libraries) and the image built and started |
| `.github/workflows/release.yml` | On a `v*` tag: the image to `ghcr.io/andybateman/tape-deck-server`, and a GitHub release |
| `CLAUDE.md` | Working rules |

## Next Steps

1. v1.2.0 released 2026-12-20 (starred tapes are kept in the favourites).
2. v1.1.0 released 2026-12-05 (Ogg Opus and Vorbis, mixtapes and the app's preflight on `/favs`, `r` and `g` track fields, Node 24 Docker actions).
3. Linked from the app's first screen and named in its help (Tape Deck v4.21.1, 2026-10-16), and from the website's Tape Deck front page and help (live 2026-10-16). Left: the TestFlight notes, written per build in App Store Connect.

## Known Issues

- The app's page keeps favourites and mixtapes in step through `/favs`, which a guest is refused; the app's iCloud carries a guest's between their own devices instead. The page doesn't send its sign-in cookie with `/favs` (as at 2026-12-05), so with a password set the server's favourites are reached only from a direct home-network connection.
- Not tried against a library of real size yet (as at 2026-10-15): the first scan reads every file's tags, and the catalogue answers 503 until it's done.

## Related projects

- [Music Library Tape Deck](../../README.md): the player this serves
