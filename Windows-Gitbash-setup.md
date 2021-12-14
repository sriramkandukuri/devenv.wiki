Install gitbash to use Mingw rather than windows cmd

## Install Fonts

Install nerd fonts from 
- (Github)[https://github.com/ryanoasis/nerd-fonts/releases]
- NerdFonts (Website)[https://www.nerdfonts.com/]

I prefer FantasqueSansMono Nerd Font

in powershell you can use below script for installing all fonts

```
git clone --depth 1 https://github.com/ryanoasis/nerd-fonts.git
cd nerd-fonts.git
.\install.ps1
```

## bashrc

Add below code to `/etc/bash.bashrc`

This enables easy to use ssh key management for passwordless authentication.

To any remote linux machine you can use `setup_ssh <userid>@<remoteip>` to share the keys.

```
create_pkeys ()
{
    cd ~;
    ssh-keygen -t rsa;
    cd -
}

setup_ssh ()
{
        if [ ! -f ~/.ssh/id_rsa.pub ]; then
                create_pkeys;
        fi;
        cd ~;
        TERM=xterm-256color ssh -o ServerAliveInterval=60 $@ mkdir -p .ssh;
        cat .ssh/id_rsa.pub | TERM=xterm-256color ssh -o ServerAliveInterval=60 $@ 'cat >> .ssh/authorized_keys';
        TERM=xterm-256color ssh -o ServerAliveInterval=60 $@ "chmod 700 .ssh; chmod 640 .ssh/authorized_keys";
        cd -
}
export DISPLAY=localhost:0

alias ssh="ssh -XYC"
```

## GitBash UI Settings

Access GitBash Options 

> from titlebar -> right click -> options

Font selection

> Options -> Text -> Change font to some nerd font

Set `Ctrl+Mouse` to send all mouse events to Gitbash instead of application running inside Gitbash

> Options -> Mouse -> Application mouse mode -> Modifier for overriding default -> select `Ctrl`




