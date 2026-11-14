# MusicGrabber

[MusicGrabber](https://github.com/dbv111m/musicgrabber) is a free and open-source, self-hostable
software for obtaining [music](/wiki/audio_%28general%29.md) through a web interface.
It searches several sources, including YouTube, SoundCloud and Monochrome, and can import
public Spotify playlists and albums.
Music is downloaded from the configured sources rather than directly from Spotify.
It can supply genuine lossless `.flac` files in 16-bit/44.1 kHz quality without a streaming account.
The main source for its music is [Monochrome](https://monochrome.st/). 
By default, MusicGrabber does not use [BitTorrent](/wiki/bittorrent.md).
Optional Soulseek integration uses peer-to-peer transfers, but is disabled by default.
MusicGrabber downloads files and is not itself a music streaming server.

## Setup

MusicGrabber can be set up with [Docker](/wiki/docker.md) using the
[g33kphr33k image](/wiki/docker/g33kphr33k_-_musicgrabber.md).
The official installation documentation is available on
[GitHub](https://github.com/dbv111m/musicgrabber#quick-start).
