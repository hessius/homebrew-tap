# homebrew-tap

Homebrew tap for [Nollpost](https://github.com/Hessius/nollpost).

## Installation

```bash
brew tap hessius/tap
brew trust hessius/tap   # required once on Homebrew 7.0+
brew install hessius/tap/nollpost
```

After installation:

```bash
nollpost setup
nollpost doctor

# Optional menu-bar launcher:
open "$(brew --prefix nollpost)/Nollpost.app"
```
