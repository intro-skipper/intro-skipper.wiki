First, select the desired show under **Select TV series / movie to manage**.

Then select a season under **Select season to manage**. Jellyfin treats each season as a separate item, so configure them individually.

Choose the analysis types in **Analyzer actions**. If a season has no useful chapters, try Chromaprint. Choose **None** if you want to manage timestamps manually. After changing an analyzer action, use **Scan Season** to apply it.

Shows must be edited in pairs, selected under **Select a first and second episode**. After selecting both episodes, the current settings and additional controls appear.

Each pair shows the current timestamps in the Introduction timestamp editor. Select a value to view and edit its time in seconds, then choose **Update timestamps** to save.

The Fingerprint Visualizer shows how Chromaprint matched segments between the selected episodes. Hover over a section to see the match strength.

Use **Erase timestamps** to remove automatic results and analysis state. User-created segments are kept. The erase dialog can include cached fingerprints; its **Let deleted segments be detected again** option removes deletion locks so a later scan can recreate automatic segments that were previously deleted. Without that option, deleted automatic ranges remain suppressed.
