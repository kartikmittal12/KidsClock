# Kids Clock (digital, IST)

Separate page from the Jungle Time clock. Live URL once GitHub Pages is on:
`https://kartikmittal12.github.io/KidsClock/digital-clock/`

## iPad mini 2 setup (iOS 12, landscape)
1. Open the URL in Safari → Share → **Add to Home Screen**. Launch it from that icon (full screen, no Safari bars).
2. Keep-awake is built in: after **Start the clock** is tapped, a tiny invisible silent video loops so iOS does not auto-lock (newer devices also use the Wake Lock API). If the iPad still dims, set Settings → Display & Brightness → **Auto-Lock → Never** as a guaranteed backup.
3. Tap **Start the clock** once (iPad allows sound only after a tap).
4. Optional: Settings → General → Accessibility → **Guided Access** to lock the iPad to the clock.
5. If there is no tick sound, check the side mute switch / volume.

## Behaviour
- India time (UTC+5:30), 12-hour, hh:mm:ss with AM/PM.
- Soft tick-tock each second; silent and dimmed (night look) from 9 PM to 6 AM.
- 7 themes, one per weekday, switching at midnight IST.
- Preview: `?theme=0`…`?theme=6` (Sun…Sat), `?night=1` / `?night=0`.

## Battery and brightness
- **Battery:** Safari never lets websites read the battery. In home-screen mode iOS shows its own status bar at the top
  (the page adds a soft shade so it stays readable). Turn on Settings → Battery → **Battery Percentage** to see the %.
- **☀️ Dimmer:** darkens the clock on screen (0–85%), with separate saved levels for day and night (night starts at 40%).
  A website cannot change the iPad's real backlight; for that use Control Center or auto-brightness.
