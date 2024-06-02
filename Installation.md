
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