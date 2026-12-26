# Divoom Pixoo 64 Setup Guide

Connect a Divoom Pixoo 64 on your local network so FiestaBoard shows your pages on it.

## Overview

**What it does:** FiestaBoard draws each page on the Pixoo's 64 × 64 LED matrix as a grid of
characters (8 rows × 10 columns at text size Large, 10 × 16 at Small), and animates each change of page with FiestaBoard's LED
transitions. Everything stays on your
network; no Divoom account or cloud service is involved, unless you choose the optional Divoom
lookup to find the device.

**Prerequisites:**

- A **Divoom Pixoo 64** set up with the Divoom app and connected to your Wi-Fi. The smaller Pixoo
  16 and Pixoo 32 are not supported: they cannot fit FiestaBoard's minimum 3 × 15 grid.
- **FiestaBoard 10.0.0 or later**, on the same network as the Pixoo.
- The Pixoo's **IP address**. **Find my Pixoo** in the board settings searches your network for
  it. If that finds nothing, look in the Divoom app under the device's settings, or in your
  router's list of connected devices. A fixed (reserved) address in your router stops it from
  changing.

> Output plugins are a beta feature. The plugin's device behaviour was measured on a real Pixoo 64;
> see [Verify on your device](../README.md#verify-on-your-device) for what was verified and what
> is still to be confirmed.

## Quick Setup

1. **Enable** — In FiestaBoard, go to **Settings → Beta** and turn on **Output Plugins**. Then
   install this plugin from its repository:

   ```bash
   curl -X POST http://localhost:4420/api/plugins/install \
     -H "Content-Type: application/json" \
     -d '{"repository": "https://github.com/Fiestaboard/fiestaboard-output--divoom-pixoo"}'
   ```

2. **Configure** — Create a board driven by the Pixoo, with its IP address as `host`. In the
   board settings, **Find my Pixoo** fills it in; you can always type it instead. Through the
   API, the address below is an example; use your Pixoo's. `brightness` is optional.

   ```bash
   curl -X POST http://localhost:4420/api/outputs/divoom_pixoo/boards \
     -H "Content-Type: application/json" \
     -d '{
           "name": "Pixoo",
           "device_model": "divoom_pixoo64",
           "output_config": {"host": "192.168.1.50", "brightness": 60}
         }'
   ```

   FiestaBoard answers with the new board, sized 8 rows × 10 columns (text size Large). Add
   `"font": "3x5"` to `output_config` for Small, 10 rows × 16 columns; see [Text size](#text-size).

3. **Template** — Assign pages to the new board as you would for any board. At Small, pages written for a
   Vestaboard Note (3 × 15) fit as they are; anything wider than the board's columns (10 at Large,
   16 at Small) or taller than its rows (8 or 10) is cut off.

4. **View** — Send a page to the board. The Pixoo shows it in about half a second. The first page
   may take about a second, while the Pixoo switches away from its clock face. Page changes play
   the board's transition (a flip by default), then settle on the new page.

## What it shows

| Content | On the Pixoo |
| --- | --- |
| Grid | 8 rows × 10 columns (Large) or 10 rows × 16 columns (Small) |
| Letters, digits, punctuation | White 5×7 (Large) or 3×5 (Small) pixel characters on black |
| `{63}`–`{68}` | Solid red, orange, yellow, green, blue or violet cells |
| `{69}` | Solid white cell |
| `{70}`, `{71}` | Unlit (black) cells |
| Colour spans (`{red:HOT}`) | Letters in that colour |
| Icons (`{icon:sun}`) | The icon's picture in the board's face |
| Characters with no glyph | FiestaBoard's fallback for the board's set (`led_5x7` or `led_3x5`) |
| Pixel canvases | Drawn over the text, pixel for pixel (FiestaBoard with canvas pages) |

Page changes play the board's transition: flip by default, or another from the transition menu
(slide, wipe, cascade, dissolve, fade) as FiestaBoard offers them for this display. The Pixoo
shows about five frames a second, so a flip is a quick, stepped scramble rather than the smooth
half-flaps of a faster panel; it takes two to three seconds. Fade dims the screen to black, swaps
the page and brightens it again, unless you set **Fade style** to Blend. Choose None for an
instant cut. FiestaBoard starts at most one update per second.

### Text size

**Text size** on the board screen picks the face the Pixoo draws in:

- **Large** (5×7 pixels, 8 rows × 10 columns): the easiest to read across a room, and lowercase
  reads well. New boards start here.
- **Small** (3×5 pixels, 10 rows × 16 columns): fits more text, and pages written for a Vestaboard
  Note fit. Best in uppercase: 3×5 lowercase `m`, `n`, `u` and `w` are hard to tell apart from a
  distance.

Changing it resizes the board, and FiestaBoard lays its pages out again on the new grid. A board
made before version 0.5.0 keeps Small until you change it.

### Mounting orientation

Set **Orientation** in the board settings to rotate the output image clockwise by 0°, 90°,
180° or 270°. For example, a Pixoo mounted 90° clockwise needs a 270° clockwise image
correction. Through the API, add `"orientation": 270` to `output_config`.

The default is 0° and existing boards keep their current output. Rotation applies to text,
pixel canvases, sequences and every transition frame. The app preview stays logically upright;
the 64 × 64 output and page dimensions do not change.

## Configuration Reference

| Setting | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `host` | string | Yes | — | The Pixoo's IP address or hostname, optionally with a port and path. Defaults to HTTP port 80 `/post`; explicit HTTP(S) endpoints keep their port and path. Credentials, query strings and fragments are not supported. |
| `orientation` | integer: `0`, `90`, `180`, `270` | No | `0` | Clockwise image correction for mounting. Preview and page dimensions stay unchanged. |
| `brightness` | integer, 0–100 | No | the device's own | Screen brightness, applied after the first page lands. Leave it out to keep the brightness you set in the Divoom app. |
| `font` | `"5x7"` or `"3x5"` | No | `"5x7"` | **Text size** on the board screen. Large (`"5x7"`) draws 5×7-pixel letters on 8 rows × 10 columns: the easiest to read across a room, and lowercase reads well. Small (`"3x5"`) draws 3×5-pixel letters on 10 rows × 16 columns: more text fits, best in uppercase. Changing it resizes the board and its pages. New boards start Large; a board made before 0.5.0 keeps Small. |
| `tile_gap` | `"gap"` or `"fill"` | No | `"gap"` | **Tile style** on the board screen. Gaps keeps the one-pixel line between neighbouring color tiles; Seamless lights it when both are the same color, so a row of tiles reads as one solid bar. A corner pixel lights only when all four cells around it match. |
| `block_padding` | `0` or `1` | No | `0` | **Block padding** on the board screen. 1 pixel grows the background of highlighted text (`{black/white:TEXT}`) one pixel on every side, so the letters never touch its edge. It never covers a neighbouring character, and a pixel between two different colors stays dark. |
| `fade_style` | `"black"` or `"blend"` | No | `"black"` | **Fade style**: how the Fade transition looks. Through black streams six pixel frames in about a second without changing persistent brightness. Blend cross-fades the two pages. Both are stepped at about 5 fps. |
| `mac` | string, 12 hex digits | No | — | The Pixoo's MAC address, filled in by the Divoom cloud lookup. With it saved, the lookup finds this Pixoo again after its IP address changes. |

**Environment variables**

| Variable | Description |
| --- | --- |
| `FIESTABOARD_OUTPUTS_ALLOW_HOSTS` | Comma-separated hosts FiestaBoard may send board traffic to. When set, the Pixoo's address must be in the list, or the plugin never contacts it and the connection test reports it as blocked. Unset allows every host. |

The plugin itself needs no environment variables, API keys or passwords: the Pixoo's local API has
no authentication.

## Troubleshooting

**Find my Pixoo finds nothing**

- Make sure the Pixoo is on and on the same network as the device you opened FiestaBoard on.
- Enter your network, for example `192.168.1.0/24`, and search again. FiestaBoard in Docker
  sees a container network of its own, so it cannot always tell which network to search.
  A home network numbered outside the private ranges (not `192.168.x.x`, `10.x.x.x` or
  `172.16–31.x.x`) is never searched on its own: type it, as a /24 or smaller.
- If `FIESTABOARD_OUTPUTS_ALLOW_HOSTS` is set (development setups set it), only the hosts it
  lists are asked: set it empty to search.
- **Ask Divoom's servers which Pixoos are on your network** is the opt-in fallback. It sends
  one request to Divoom's cloud, which sees your public IP address. It also fills in the Pixoo's
  MAC address, so next time it can find the same Pixoo even if its address changed.
- Or type the address from the Divoom app or your router.

**Using an explicit endpoint**

- **Enter address manually** focuses **Device address**. Put the full endpoint there, for
  example `http://192.0.2.10:9000/divoom_api`, then select **Test connection**. A bare address
  or trailing `/` still uses `/post`.
- **Network to search** accepts an IP or subnet; it does not configure a port or path.
  Discovery always uses port 80 `/post`.
- The endpoint must accept Pixoo JSON commands, including `Channel/GetAllConf` and the image
  upload commands. This example does not establish compatibility with any firmware or
  gateway, and a passing connection test is not proof that image uploads will work.
- Automatic cloud recovery will not replace a custom port, path or HTTPS endpoint. Update
  it manually if it changes. An explicit cloud lookup can fill in the native port-80 address.

**The connection test says it could not connect**

- Check the IP address in the Divoom app or your router; it may have changed. Reserve a fixed
  address for the Pixoo in your router.
- Make sure the Pixoo is powered on and on the same network (and VLAN) as FiestaBoard.

**The connection test says the device did not answer**

- The Pixoo accepted the connection but never replied. Unplug it for a few seconds, plug it back
  in, and test again.

**The connection test says the device answered, but not like a Pixoo 64**

- Another device has that address. Check the IP address again.

**The connection test says the host is not allowed**

- `FIESTABOARD_OUTPUTS_ALLOW_HOSTS` is set and does not include the Pixoo's address. Add it, or
  unset the variable.

**The Pixoo moved to a new address**

- If the board has a saved MAC address, FiestaBoard finds the Pixoo again by itself within a minute or
  two of it going quiet: it asks Divoom's cloud where that MAC address is now and saves the
  new address. The cloud lookup button fills in the MAC address.
- To find it straight away, click **Ask Divoom's servers which Pixoos are on your network**.
  Without a saved MAC address, use **Find my Pixoo**.
- Reserving a fixed address for the Pixoo in your router stops it moving at all.

**The Pixoo shows its own clock after a restart**

- Unplugging or restarting the Pixoo clears FiestaBoard's picture. FiestaBoard notices the
  restart within about half a minute and sends the page again. Needs a FiestaBoard with the
  device poll (`next` from October 2026); older versions wait until the page changes.

**Another app changed the Pixoo's picture**

- When a script, and possibly the Divoom app (unverified on hardware), uploads an image to the
  Pixoo without resetting its picture counter, FiestaBoard notices within about half a minute,
  marks the board as out of sync and sends the page again. Needs a FiestaBoard that reports
  overwritten boards; older versions with the device poll treat it as a restart and send the
  page again.
- Turn off the board's **Restore automatically** setting to leave the other app's image up
  instead. Your page comes back when it next changes. After reporting one overwrite, FiestaBoard
  cannot notice another change until it writes to the Pixoo again.
- Many clients, including the popular `pixoo` Python library, reset the counter before
  uploading. FiestaBoard cannot tell that from a restart, so it always sends the page again
  (whatever **Restore automatically** says), or, when the counts happen to match, notices
  nothing.
- Changing the channel or clock face in the Divoom app, without uploading an image, cannot be
  detected: the Pixoo does not report what it shows. The page comes back when it next changes.
- Use one FiestaBoard board per Pixoo. Two boards driving the same device each see the other as
  "another app" and keep sending their own page over it.

**The Pixoo stopped updating after a while**

- Community reports say the device can freeze after many uploads. The plugin resets the device's
  upload counter regularly to prevent this; if it still happens, restart the Pixoo and
  [open an issue](https://github.com/Fiestaboard/fiestaboard-output--divoom-pixoo/issues) with
  roughly how long it ran and how often pages changed.

**Updates are refused for a few minutes after errors**

- After three failed writes in a row, FiestaBoard pauses that device for a few minutes so a
  dead device does not slow everything down. Fix the connection and it resumes on its own.

**Brightness does not change**

- Brightness is applied after the first page lands. If the device rejected it, the plugin tries
  again after the next page.

**The screen stays dim after a fade**

- A fade through black now changes pixels rather than persistent brightness. An interrupted
  fade may leave a dim pixel frame until the next successful page send, but it does not dim
  future pages. If an older plugin version left the device's brightness low, set it in the
  Divoom app or add an explicit `brightness` setting here. The new six-frame fade has mock-test
  coverage; physical smoothness and frame delivery still need validation.
