
# Install by hand

Go to https://github.com/linux-china/zawk/releases and download.

# Mac with Homebrew 

```
$ brew install --no-quarantine linux-china/tap/zawk
$ sudo xattr -r -d com.apple.quarantine $(readlink -f $(brew --prefix zawk))/bin/zawk
```

# Cargo 

```
$ cargo install zawk
```

# JetBrains IDE awk plugin

Please visit https://github.com/linux-china/zawk/releases/tag/v0.5.8 and install intellij-awk-0.4.4.zip manually.