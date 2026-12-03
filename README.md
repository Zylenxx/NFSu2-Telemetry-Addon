# NFSu2-Telemetry-Addon
An addon in form of a browser extension for NFSu2 that reads locally available data and formats it for display. 
F10 to toggle it on. Intended to make use of the Hud-Off mode which runs on the same key.


<img width="1766" height="995" alt="image" src="https://github.com/user-attachments/assets/06648810-3db7-4b25-a33b-f5a43f144901" />

Currently Available Features:
 - Speed display
 - Nitrous display
 - Gear display
 - Inertia display
 - RPM display
 - Current Wheel slip state
 - Throttle and Brake inputs

 The following features will need future updates and may not be fully available, requiring the user to obtain and parse these locally if mentioned:
  - BHP and turbo display (They kind of need like a parsed globalB.bun file because the game doesnt actually return that)
  - Drift Angle (an update will add this later; This is not being supplied and currently does not exist in the website itself outside of dyno testing and drift races)
  - Color Scheme (This requires reading your car and savefile; This might be impossible for now until these have been exposed for local use.)
  - Native F9 Menu integration (This is impossible as the F9 menu is abstracted and inserting columns for use in mods is currently not possible)
