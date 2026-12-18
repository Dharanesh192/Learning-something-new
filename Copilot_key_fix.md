# Lenovo Copilot Key Problem Report — EndeavourOS

## 1. Problem Faced

**System:** EndeavourOS (Arch Linux) with KDE Plasma (Wayland)

**Problem:** The Lenovo Copilot key was not working as expected in Linux.

- Pressing the Copilot key did not open any application.
- Linux detected the key, but KDE Plasma couldn't correctly register it as a keyboard shortcut.
- KDE recorded only `Meta + Shift`, ignoring the additional `XF86Assistant` key.

### Original key combination

Using keyboard event detection, we discovered that the Copilot key sends:

```text
Meta + Shift + F23
```

KDE identified `F23` as `XF86Assistant`, but its shortcut recorder did not register the complete combination.

## 2. Solution

We used **keyd**, a Linux keyboard remapping tool, to convert the Copilot key into a shortcut KDE recognizes.

**Original combination:**

```text
Meta + Shift + F23
```

**New combination:**

```text
Meta + Shift + F12
```

After remapping, KDE successfully recognized the shortcut.

### Configuration file

**Location:** `/etc/keyd/copilot.conf`

```ini
[ids]
0001:0001:09b4e68d

[main]
leftmeta+leftshift+f23 = M-S-f12
```

**Explanation:**

- `[ids]` — Identifies the keyboard to which the configuration applies.
- `0001:0001:09b4e68d` — Keyboard identifier obtained through `keyd monitor`.
- `[main]` — Defines the default key mappings.
- `leftmeta+leftshift+f23` — Original Copilot key combination.
- `M-S-f12` — New combination: Meta + Shift + F12.

### Apply the changes

```bash
sudo keyd reload
```

The remapping becomes active after reloading keyd.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| `wev` | Identified the keyboard events received by KDE Wayland. |
| `keyd` | Remapped the unsupported key combination into a usable shortcut. |
| `keyd monitor` | Identified the physical keyboard and its key events. |
| KDE System Settings | Assigned the new shortcut to an application. |
| `systemctl` | Enabled and started the keyd background service. |

### Important commands

**Install keyd:**

```bash
sudo pacman -S keyd
```

**Enable and start the service:**

```bash
sudo systemctl enable --now keyd
```

**Monitor keyboard events:**

```bash
sudo keyd monitor
```

**Edit the configuration:**

```bash
sudo nano /etc/keyd/copilot.conf
```

**Reload the configuration:**

```bash
sudo keyd reload
```

**Check service status:**

```bash
systemctl is-active keyd
```

## 4. Simple Working Explanation

1. Pressing the Copilot key originally sends `Meta + Shift + F23`.
2. KDE Plasma fails to recognize the complete combination as a shortcut.
3. The `keyd` background service intercepts and remaps the combination.
4. It produces `Meta + Shift + F12`.
5. KDE recognizes the new combination and launches the assigned application.

### Workflow

```text
Lenovo Copilot Key
        |
        v
Meta + Shift + F23
        |
        v
keyd (Keyboard Remapping)
        |
        v
Meta + Shift + F12
        |
        v
KDE Plasma Shortcut
        |
        v
Assigned Application Opens
```

## 5. Troubleshooting and Reverting

**If the shortcut stops working:**

Check whether keyd is running:

```bash
systemctl is-active keyd
```

Reload the configuration:

```bash
sudo keyd reload
```

**To disable the custom remapping:**

```bash
sudo mv /etc/keyd/copilot.conf /etc/keyd/copilot.conf.disabled
sudo keyd reload
```

This disables our custom mapping and restores the original key behavior, assuming no other remapping rules apply.

## 6. Final Result

| Item | Result |
|---|---|
| Copilot hardware key | Working |
| Original shortcut | Meta + Shift + F23 |
| Problem | KDE ignored XF86Assistant during shortcut recording |
| Solution | Remap using keyd |
| New shortcut | Meta + Shift + F12 |
| Configuration | `/etc/keyd/copilot.conf` |
| Final status | Working successfully |

## Key Takeaway

**The Copilot key was not physically broken. Linux detected it correctly, but KDE Plasma did not recognize its original key combination for shortcut assignment. Using `keyd`, we converted that combination into a shortcut KDE supports.**
