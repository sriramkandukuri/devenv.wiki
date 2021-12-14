If you are working on windows and you are running devenv on any remote linux server please follow below steps for sharing clipboard.

Make sure you are on latest commit of devenv 'cd ~/devenv; git pull` is always recommended

## Setup

```
Windows(GitBash) -> linux(devenv)
```

Start xserver on windows I prefer [VcXsrv](https://github.com/ArcticaProject/vcxsrv), it is suggested to place a shortcut in startup directory so by default xserver runs on windows.

Add below line to GitBash bashrc `/etc/bash.bashrc`

```
export DISPLAY=localhost:0
```

Then connect to any linux host using below command which allows xforwarding with compression(for fast data transfers)

```
ssh -XYC <user>@<remote host ip>
```

## Usage

On remote server:
- Copying any text from vim copies to xservers clipboard, then you can normally paste it on windows.
- Copying text from tmux console, use copymode and select text and press `y`

## Note

If you have existing TMUX sessions, and recently pulled in the changes, you need to run `sbash` for refreshing the environment

