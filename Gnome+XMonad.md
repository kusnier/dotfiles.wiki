1) Install XMonad

    sudo apt-get install xmonad


2) Configure XMonad to interact happily with gnome. Make a file ~/.xmonad/xmonad.hs, and put in it:

    import XMonad
    import XMonad.Config.Gnome

    main = xmonad gnomeConfig

Compile this config file by typing `xmonad --recompile` at the terminal.

3) Tell gnome to use xmonad instead of metacity. At the terminal, enter:

    gconftool-2 -s /desktop/gnome/session/required_components/windowmanager xmonad --type string

And you’re done! Logout, and log back in. The gnome-panel will happily coexist with the tiling window manager.
