# repo-ing/homebrew-tap

Homebrew formulae for [Pawket](https://github.com/repo-ing/pawket).

```sh
brew install repo-ing/tap/pawket
```

This also installs FFmpeg and yt-dlp, which Pawket uses for YouTube and the other sites yt-dlp supports. Then run `pawket serve --open` for the web app, or `pawket get URL --format mp3` from the command line.

`Formula/pawket.rb` is written by Pawket's release workflow for each release, with every download's SHA-256 pinned. Please report problems in [repo-ing/pawket](https://github.com/repo-ing/pawket/issues).
