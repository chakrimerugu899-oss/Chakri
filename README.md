# Chakri Studio

Create silent, animated 1080p videos from JSON. The editor runs locally in your browser without an account, server, or dependencies.

## Make your first video

1. Download [the project ZIP](https://github.com/chakrimerugu899-oss/Chakri/archive/refs/heads/main.zip), extract it and open `index.html` in desktop Chrome.
2. Press **Play** to preview the nine-second example. Drag the timeline to inspect a frame.
3. Edit the JSON and select **Apply code**. Copy your JSON to a file if you want to keep it after closing the tab.
4. Select **Export video** and keep the tab visible for the full duration. Select **Download** when ready. Chrome chooses MP4 or WebM based on encoder support.

## Personalize the scenes

Set `channel`, `pageId`, `url` and `description` to public text you want printed on the video. An empty string hides the field. Each field accepts up to 100 characters.

Each object in `scenes` describes one animated title card.

```json
{
  "title": "My first video",
  "caption": "EPISODE 01",
  "seconds": 4,
  "color": "#88caff"
}
```

Use a title of 1–48 characters, a caption of up to 80 characters, a duration of 1–60 seconds and a six-digit hex color. Keep the project within five minutes. Short lines are easiest to read.

If export stops when switching tabs, return to the editor and start the export again. Recording runs in real time and frame rate depends on your device.
