# Fix Razer Kraken Mic on Ubuntu (Realtek ALC256)

This guide provides a definitive fix for Razer headsets (and probably other combo-jack headsets) where the microphone is either not detected or stays silent on **Realtek ALC256** codecs.

### The issue I was facing:

No mic detected on Ubuntu 24 with a Razer Kraken Headset, but headphones worked fine. I tried many things, but nothing worked. (`Analog Stereo Duplex` setting on `pavucontrol` wasn't fixing the issue so I knew I had to dig deeper for this one)

### 🛠 What this solution does:
1.  **Forces Sound Card Model**: Adds a kernel parameter to force jack sensing and microphone bias (using the `alc256-asus-mic` model).
2.  **Pin Overriding**: Reassigns internal hardware pins to force the jack port to act as a "Headset" (Headphones + Mic) instead of simple Headphones.
3.  **Enables Capture**: Ensures the "Headset" channel is correctly toggled for recording in ALSA.

### Quick Start
1.  Run the `fix_razer_mic.sh` script with sudo.
2.  **Reboot** your computer.
3.  If the mic is detected but silent: Open `alsamixer`, select your Realtek card (**F6**), navigate to **Headset**, and press **SPACE** to enable **[CAPTURE]**.

---

## 💻 Automation Script: `fix_razer_mic.sh`

Create a file named `fix_razer_mic.sh`, paste the code below, and give it execution rights with `chmod +x fix_razer_mic.sh`.

```bash
#!/bin/bash

# Razer Kraken / Realtek ALC256 Microphone Fix Script
# Usage: sudo ./fix_razer_mic.sh

if [[ $EUID -ne 0 ]]; then
   echo "This script must be run as root (sudo)." 
   exit 1
fi

echo "--- Starting Razer Mic Fix (ALC256) ---"

# 1. Install necessary tools
echo "[1/4] Installing audio tools..."
apt update && apt install -y alsa-tools-gui alsa-utils pavucontrol

# 2. Add option to snd-hda-intel module
echo "[2/4] Configuring sound card model in alsa-base.conf..."
CONF_FILE="/etc/modprobe.d/alsa-base.conf"
LINE="options snd-hda-intel model=alc256-asus-mic"

if grep -q "snd-hda-intel model=" "$CONF_FILE"; then
    sed -i "s/options snd-hda-intel model=.*/$LINE/" "$CONF_FILE"
else
    echo "$LINE" >> "$CONF_FILE"
fi

# 3. Apply Pin Overrides (Manual hdajackretask simulation)
# This creates a boot-override for Pin 0x21 (Headset) and 0x19 (Mic)
echo "[3/4] Applying Boot Overrides for Pins 0x21 and 0x19..."
mkdir -p /lib/firmware

PATCH_FILE="/lib/firmware/hda-jack-retask.fw"
cat <<EOF > $PATCH_FILE
[codec]
0x10ec0256 0x00000000 0

[pincfg]
0x19 0x01a1913c
0x21 0x0121101f
EOF

# Tell the kernel to load this custom firmware on boot
echo "options snd-hda-intel patch=hda-jack-retask.fw" > /etc/modprobe.d/hda-jack-retask.conf

# 4. Finalizing
echo "[4/4] Done!"
echo "--------------------------------------------------------"
echo "IMPORTANT: Restart your computer now."
echo "After rebooting:"
echo "1. Run 'alsamixer'"
echo "2. Press F6 -> Select Realtek"
echo "3. Move to 'Headset' and press SPACE to enable [CAPTURE]"
echo "4. Check 'pavucontrol' to ensure 'Headset Microphone' is selected."
echo "--------------------------------------------------------"
```
### Doing it manually with hdajackretask:

If you prefer a GUI approach instead of the script:

1. Install the required tool by running: `sudo apt install alsa-tools-gui`
2. Open your terminal and run `hdajackretask`.
3. In the application, select your Realtek codec in the **Select a codec** dropdown at the top.
4. Check the **Show unconnected pins** box on the right side.
5. Scroll down to find **Pin ID: 0x19**, check **Override**, and set it to **Microphone**.
6. Find **Pin ID: 0x21**, check **Override**, and set it to **Headphone** (or **Headset**).
7. Click **Apply now** to test. If it works, click **Install boot override** to make it permanent. (you should see your mic detected in the audio settings)
8. Edit the file `/etc/modprobe.d/alsa-base.conf` and add the line `options snd-hda-intel model=alc256-asus-mic`.
9. Reboot your computer.

### Why this works:
* **ALC256-ASUS-MIC**: This specific kernel model string is the "golden key" for the ALC256 chip. It enables the specific voltage (Mic Bias) needed by Razer microphones to actually send a signal.
* **Pin 0x21 & 0x19**: On many laptops, the physical jack is internally wired to these pins. Forcing them to "Headset" mode prevents the system from ignoring the 4th ring (the microphone contact) on your Razer jack.

Enjoy your crystal-clear audio! 🎧✨