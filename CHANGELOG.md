# Changelog - Tape Deck Server

## Unreleased

- **Ogg Opus and Ogg Vorbis are listed** (2026-12-05). The app plays both now, so `.opus` and `.ogg` files join the library, served as `audio/ogg` with byte ranges like the rest. An Ogg file is listed only if its first page names Opus or Vorbis, so Theora, Speex and junk with an `.ogg` name stay out, with or without mutagen. Tags (title, length) come through mutagen as for the other kinds, and the cover can be the art in an Ogg file's own tags (a `metadata_block_picture` comment). The checks use two tiny embedded files (`tests/ogg_fixtures.py`), so they need no encoder.
- **Housekeeping:** nested under Music Library Tape Deck on 2026-11-03 (its own git repository, ignored by the parent repository).

## 2026-10-16: Linked from Tape Deck and its website

- **Where people find it.** Tape Deck v4.21.1 links to this repository from its first screen, under the music server's address, and names it in the in-app help; the website's Tape Deck front page and help link to it too, live the same day. The README's next step says so; what's left is a line in the TestFlight notes.

## 2026-10-15: Project created, v1.0.0 released

- **What it is** (Andy: "this little Python server that serves as a tiny headless Docker container or app where I can let people serve their own files … so I can stick it on GitHub and release it"). His choices: a server for the app alone, not the web player; its own public repository; Docker and a plain script; MIT.
- **`tape_deck_server.py`**: scans Artist/Album/tracks as the Tape Deck generator does (discs nest, folders give the artist and album, tags the title and length, a tag cache by path, size and date), makes 160-pixel covers from a folder image or the tracks' art, and serves the catalogue (gzipped, with an ETag), the audio with ranges and If-Range, the covers, `/favs`, `/login`, `/logout` and `/health`. The folder is read again every 15 minutes.
- **Two passwords, not one.** The first design had one password and treated anyone signing in with it as a guest, as Tape Deck's own server does; behind a reverse proxy, where nobody can be placed by address, that left the owner without favourites. So `TAPE_PASSWORD` is the owner's and `TAPE_GUEST_PASSWORD` a guest's, the cookie signed for one or the other.
- **Docker asks everyone.** In the image a caller through a published port arrived from the bridge's private address, which counted as home and skipped the password; the image now sets `TAPE_HOME_NETWORKS=none`, and the CI checks a published port is asked.
- **Checked:** `tests/test_server.py`, 17 tests, with Python 3.15 with and without mutagen and Pillow (the cover test skipped without). The image built and run under colima: 233 MB, the user `tapedeck` (Debian already has a `tape` group), the password asked through the published port. The Tape Deck app in the iOS simulator against the script (signed in as a guest, the catalogue read, an album it hadn't had downloaded and played) and against the container (signed in as the owner, 6 tracks and the cover).
- **Published** (Andy: "do it"): the public repository `andybateman/tape-deck-server`, after `gh` was given the `workflow` scope to push the workflows. The first CI runs failed on the workflow itself, not the server: Docker refused a one-letter container name, and the password check's container had no music folder, so the server rightly wouldn't start. `actions/checkout` and `actions/setup-python` moved to their Node 24 majors. Then CI passed (four test jobs and the image) and `v1.0.0` was tagged.
- **Wrap-up:** ruff (with Andy's global rules) found nothing that changed behaviour: the scripts made executable for their shebangs, the tests' class attributes marked `ClassVar`, a few small tidies, and the broad `except Exception` catches kept on purpose with a `noqa` saying why (a damaged audio file can raise anything from mutagen or Pillow, and one failed scan mustn't stop the server). The tests pass.
