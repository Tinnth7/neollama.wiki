<html><head></head><body><h1>System Detection</h1>
<p>With <code>auto_detect = true</code> (default), Neollama checks your PC once at startup and tells the AI, so it does not need to run commands to find out. Type <code>/system</code> to see exactly what it was told.</p>
<h2>What is detected</h2>

Fact | How
-- | --
Distro | os-release (pretty name)
Package manager | First found of pacman, dnf, apt, zypper, xbps-install, apk, emerge, nix-env
Shell | $SHELL. The AI is reminded that commands run with sh, so it writes plain POSIX syntax
Graphical session | WAYLAND_DISPLAY / DISPLAY. If none, the AI is told not to launch graphical apps
Desktop | XDG_CURRENT_DESKTOP or DESKTOP_SESSION
Settings app | The first installed app for that desktop
Window manager config | For window managers, the usual config file path
Extra settings tools | Any installed of pavucontrol, nm-connection-manager, blueman-manager, blueberry, nwg-look, lxappearance, wdisplays, nwg-displays, arandr


<h2>Known desktops (with settings app)</h2>
<p>Budgie, COSMIC, Pantheon, Cinnamon, GNOME (and Unity), KDE Plasma, XFCE, MATE, LXQt, Deepin.</p>
<h2>Known window managers (with config file)</h2>
<p>niri, Hyprland, sway, i3, river, bspwm, labwc, Openbox, awesome, qtile. Anything else is reported by name as a window manager without a settings app.</p>
<h2>Opening apps</h2>
<p>The AI knows it can open graphical apps by launching them detached (<code>setsid -f APP &gt;/dev/null 2&gt;&amp;1</code>), and use <code>xdg-open</code> for folders, files and links. If your desktop has a known settings app, the conversation includes an example of opening it.</p>
<h2>Turning it off</h2>
<p>With <code>auto_detect = false</code>, the AI is told nothing about your PC and must find out itself by running commands (each needs your approval). This applies when Neollama starts.</p></body></html>