LUNA Multitrack Creator

Create multiple fully configured tracks in a single click, complete with routing, plug-in inserts, and virtual instruments.

LUNA Multitrack Creator streamlines your session setup by automating repetitive track creation and configuration tasks. Build complex recording, production, and mixing setups in seconds, without having to configure each track individually.

Whether you're setting up a drum session, a vocal chain, or a full virtual instrument arrangement, Multitrack Creator lets you focus on making music instead of managing your session.

One click. Multiple tracks. Endless possibilities.

Multitrack Creator User Manual
Version 0.2.6 · Universal Audio LUNA

Multitrack Creator builds reusable groups of audio tracks, instrument tracks, folders, and buses. You can build a group from scratch or capture tracks from an open LUNA session, then save the group as a preset for use in other sessions.
1. Install and open
1. Download Multitrack-Creator.lunaaddon and open it with LUNA 3.1.2 or later on macOS or Windows.
2. Follow LUNA’s installation prompt.
3. Open a session and choose Add Ons → Windows → Multitrack Creator.
The interface starts in English. Use the language menu at the top of the window to switch between English and Français. Your choice is saved on this computer, and you can switch languages while editing a preset. Download Multitrack Creator
2. Build a track group
1. Click New, then Add a track.
2. Select Audio, Bus, or Instrument. Name the track and choose Mono or Stereo where available.
3. Click + Insert and select a plugin. Use Choose a preset to select a preset for that plugin. If you leave the preset unset, LUNA loads the plugin’s default setting.
4. For an instrument track, click + Instrument to select the instrument, then add any effects in the Inserts section.
5. Click + Send and bus to add a send routed to a new stereo bus. Name the bus and configure its inserts and presets. The send uses LUNA’s initial level.
6. Repeat for the other tracks. Click Create tracks to build the group in the current session, or enter a Preset name and click Save to keep it for later.
Plugin lists show the format, such as AU, VST, or VST3, when LUNA identifies it. To add a custom thumbnail, click Image… or drop a PNG, JPEG, or WebP screenshot onto the plugin’s row. Thumbnails are stored on this computer.
3. Capture tracks from a LUNA session
1. In a new or existing preset draft, click Import tracks from LUNA.
2. Check the audio and instrument tracks you want to capture. Searching the list keeps your existing selections checked.
3. Click Import selected tracks.
4. Review the imported tracks and routing, make any changes, then click Save.
The import captures standard inserts, the instrument, identifiable plugin presets, and sends or main outputs routed to auxiliary buses. It preserves folder membership, including nested and summing folders. Tracks that share a folder or destination bus in a capture share it in the resulting group.

The capture covers track configuration. Audio and MIDI clips, automation, mix settings such as levels and pans, and unsaved plugin parameter changes stay in the original session.
4. Use Kontakt 8
Multitrack Creator recalls Kontakt sounds through presets saved in LUNA’s plugin preset browser. To make a sound available in the Add On, load it in Kontakt, then save it from that browser. A name such as Studio Strings – Legato lets the Add On display Studio Strings as the library and Legato as the sound. Universal Audio guide to saving plugin presets
- For a manually configured track, add Kontakt 8 and click Choose a LUNA preset. Select the library, then the sound.
- For an imported track, the Add On uses the associated LUNA preset when it can identify it. If the association is missing or the sound has been edited, the picker opens after capture so you can select the saved preset. Click Save to keep that choice in the group.
- After creating a track, click Open Kontakt 8 to open its editor. Kontakt’s own browser is where you load sounds that have yet to be saved as LUNA presets.
5. Manage presets and undo a creation
To do this	Use this control
See what a preset contains	Click View beside its name.
Update a preset	Click View → Edit, make your changes, then click Save.
Create a saved group	Click the preset’s name in the library, or choose View → Create tracks.
Delete a saved preset	Choose View → Delete… and confirm. Tracks already created stay in the session.
Remove the group you just created	Click Undo creation while the group’s creation is still the latest entry in the session’s undo history.


The preset library is stored in LUNA’s preferences on this computer and is available across sessions. Save your draft before closing the Add On.
Troubleshooting
- A plugin or preset is missing. Check that the plugin is installed and visible in LUNA. For plugins available in multiple formats, select the same format you used to save the preset.
- Kontakt opens with the wrong sound. Open the group with View → Edit, check the assigned LUNA preset on the Kontakt track, and confirm the referenced library and samples are available in Kontakt.
- An old preset creates extra buses instead of a folder. Reimport the original tracks with the current version to capture their folder membership.
- Undo creation is unavailable. Check whether another edit was made after creating the group. The button applies only while that creation is the latest undoable action.
