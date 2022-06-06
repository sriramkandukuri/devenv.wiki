If you are working on windows and you are running devenv on any remote linux server please follow below steps for sharing clipboard.

Make sure you are on latest commit of devenv `cd ~/devenv; git pull` is always recommended

## Setup X-server

```
Windows(GitBash) -> linux(devenv)
```

Download and instal xserver on windows I prefer [VcXsrv](https://sourceforge.net/projects/vcxsrv/).

Add below line to GitBash bashrc `/etc/bash.bashrc`

```
export DISPLAY=localhost:0
```

Then connect to any linux host using below command which allows xforwarding with compression(for fast data transfers)

```
ssh -XYC <user>@<remote host ip>
```

## Run X-server at Startup

Run XLaunch, choose your desired settings, and click "Save configuration" just before Finish.

Save the config file in your Startup folder which you can find by hitting `Windows key + r` and running `shell:startup`.

## Usage

On remote server:
- Copying any text from vim copies to xservers clipboard, then you can normally paste it on windows.
- Copying text from tmux console, use copymode and select text and press `y`

## Note

If you have existing TMUX sessions, and recently pulled in the changes, you need to run `sbash` for refreshing the environment

