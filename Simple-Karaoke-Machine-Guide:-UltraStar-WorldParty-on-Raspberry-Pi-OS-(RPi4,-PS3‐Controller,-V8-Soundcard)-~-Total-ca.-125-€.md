Simple Karaoke Machine Guide: UltraStar WorldParty on Raspberry Pi OS (RPi4, PS3-Controller, V8 Soundcard) ~ Total ca. 125 €

Dies ist ein umfassender Guide, um einen Raspberry Pi 4 in eine dedizierte UltraStar WorldParty Karaoke-Konsole zu verwandeln. Das System bootet direkt in das Spiel, verwendet einen PS3-Controller als Eingabe und eine V8 Soundkarte für das Audio-Interface. Getestet unter Raspberry Pi OS 2026 (Debian 13 "Trixie" / Wayland / Labwc).

Geschätzte Kosten (Stand Januar 2026):
Raspberry Pi 4 (4GB): ~70 €
V8 Sound Card: ~20 €
PS3 Controller: ~20 €
Weiteres Zubehör: (SD-Karte, Netzteil, Gehäuse) ~15 €
Gesamt: ca. 125 €

1. Installation & Hardware-Setup
Hardware
Verbinde die V8 Soundkarte per USB (schwarzer Port) mit dem Pi.
Verbinde den PS3 Controller per USB (drücke die PS-Taste zum Aktivieren).
Schließe Lautsprecher/Kopfhörer an den "Speaker/Earphone" Ausgang der V8 an.
Software (Snap Installation)
Installiere UltraStar im Entwicklermodus, um Kompatibilitätsprobleme mit AppArmor unter Debian 13 zu umgehen.
bash
# System vorbereiten & snapd installieren
sudo apt update && sudo apt install snapd -y

# Nachfolgender Reboot ist zwingend erforderlich
sudo reboot

# NACH NEUSTART: UltraStar installieren (--devmode ist wichtig!)
sudo snap install ultrastar-worldparty --edge --devmode

# Berechtigungen für Hardware-Zugriff erteilen
sudo snap connect ultrastar-worldparty:joystick
sudo snap connect ultrastar-worldparty:audio-record
sudo snap connect ultrastar-worldparty:audio-playback
sudo snap connect ultrastar-worldparty:alsa
sudo snap connect ultrastar-worldparty:pulseaudio
sudo usermod -aG audio,video,render admin
Verwende Code mit Vorsicht.

2. System-Optimierung (Kiosk-Modus & Silent Boot)
Diese Befehle optimieren die Performance und verstecken den Desktop.
A. GPU & Boot-Parameter
bash
# GPU-Speicher für HD-Videos auf 256MB setzen
sudo sed -i 's/gpu_mem=.*/gpu_mem=256/' /boot/firmware/config.txt || echo "gpu_mem=256" | sudo tee -a /boot/firmware/config.txt

# Boot-Text unterdrücken & AppArmor für Snaps aktivieren (cmdline.txt)
[ -f /boot/firmware/cmdline.txt ] && FILE="/boot/firmware/cmdline.txt" || FILE="/boot/cmdline.txt"
sudo sed -i 's/$/ quiet splash logo.nologo vt.global_cursor_default=0 apparmor=1 security=apparmor/' $FILE

# Splash-Screen aktivieren & Dienste starten
sudo raspi-config nonint do_boot_splash 0
sudo systemctl enable --now apparmor snapd.socket snapd
Verwende Code mit Vorsicht.

B. Optik-Tuning (Desktop unsichtbar)
bash
# Taskleiste (Panel) auf Autohide setzen (labwc/wayland)
mkdir -p ~/.config
echo -e "[panel]\nautohide=true" > ~/.config/wf-panel-pi.ini

# Hintergrund schwarz & Desktop-Symbole entfernen
mkdir -p ~/.config/pcmanfm/LXDE-pi/
cat <<EOF > ~/.config/pcmanfm/LXDE-pi/desktop-items-0.conf
[*]
show_trash=0
show_mounts=0
show_documents=0
desktop_bg=#000000
desktop_fg=#000000
EOF
# Änderungen anwenden
DISPLAY=:0 pcmanfm --reconfigure
DISPLAY=:0 pcmanfm --set-wallpaper="" --wallpaper-mode=color

# Mauszeiger bei Inaktivität verstecken
sudo apt install unclutter -y
echo "@unclutter -idle 0" | sudo tee -a /etc/xdg/lxsession/LXDE-pi/autostart
Verwende Code mit Vorsicht.

3. Der Autostart-Fix für Debian 13 (Trixie)
Dies ist die Lösung für das Timing- und Kompatibilitätsproblem von Snaps unter Wayland.
bash
# Labwc Autostart-Verzeichnis erstellen
mkdir -p ~/.config/labwc

# Autostart-Befehl mit Sicherheits-Verzögerung schreiben
cat <<'EOF' > ~/.config/labwc/autostart
#!/bin/bash
sleep 15
export DISPLAY=:0
export WAYLAND_DISPLAY=wayland-0
export XDG_RUNTIME_DIR=/run/user/$(id -u)
# Erzwingt X11-Kompatibilität & PulseAudio für Stabilität
export SDL_VIDEODRIVER=x11
export GDK_BACKEND=x11
export SDL_AUDIODRIVER=pulseaudio
/usr/bin/lwrespawn /usr/bin/snap run ultrastar-worldparty &
EOF
chmod +x ~/.config/labwc/autostart

# Alte Autostart-Versuche entfernen, die stören könnten
rm -f ~/.config/autostart/ultrastar.desktop
rm -f ~/.config/lxsession/LXDE-pi/autostart
Verwende Code mit Vorsicht.

4. Konfiguration & Troubleshooting
Letzter Schritt: Reboot & Setup im Spiel
sudo reboot
Warte nach dem Erscheinen des schwarzen Bildschirms ca. 20-30 Sekunden.
Im Spiel (UltraStar WorldParty):
Audio (Optionen -> Aufnahme): Wähle als Gerät "pulse" oder "default". Setze Channels auf 2.
Controller (Optionen -> Steuerung): Weise die Tasten nativ zu (X=Enter, Kreis=Esc, D-Pad=Navigation).
Troubleshooting-Tipps
Problem: Autostart funktioniert nicht.
Lösung: Prüfe die Logdatei cat ~/.config/labwc/autostart oder erhöhe sleep 15 auf sleep 25.
Problem: EAccessViolation oder Unknown PCM sysdefault Fehler.
Lösung: Das --devmode und die export Variablen in Schritt 3 sind die Lösung.
Problem: VNC Client stürzt ab.
Lösung: Prüfe die Windows-Firewall für Port 5900/5901 und nutze RealVNC Viewer anstelle von UltraVNC.