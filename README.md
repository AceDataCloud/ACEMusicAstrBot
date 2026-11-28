# ACE Music for AstrBot

<img src="logo.png" width="72" alt="ACE Music">

Install this repository from URL through the AstrBot plugin manager. Configure `api_key` in the plugin settings and enable its tools for the assistant.

```sh
python -m pip install -r requirements.txt "astrbot>=4.28.2,<5"
python -m unittest discover
```

Get an [application API key](https://platform.acedata.cloud/console/applications?utm_source=astrbot&utm_medium=referral&utm_campaign=evergreen) with ACE Music access. Enter the raw key in the host's credential setting or server environment. Keep keys out of prompts, shared workflows and commits.

| Action | Inputs or result |
| --- | --- |
| Create song from idea | Prompt and optional model. Supply an owned asset ID and type together for v1.1 reference generation. |
| Import / get / list reference assets | Import one enabled MIDI, image or video type from HTTPS and retain the original task ID. Asset detail and paginated history are free. |
| Create song from lyrics | Lyrics, style and title. |
| Import reference MP3 | Public HTTPS MP3 URL. Save the delivered track ID. |
| Cover a track | One owned track ID, lyrics and style. |
| Blend two tracks | Two distinct compatible owned track IDs, lyrics and style. |
| Generate lyrics | Prompt and optional style. Returns lyrics or a pending task ID. |
| Retrieve task / multiple tasks | Use the original task IDs. |
| List task history | Optional page and items per page. |

Audio creation, reference import and writing lyrics are separately priced. Use the creation tool once, save its `task_id`, then retrieve the same task. If the connection breaks before a task ID arrives, inspect task history before resubmitting. The task state and `response` carry completion and partial failures. A partial result can contain one usable track. Play delivered tracks from `response.data[].audio_url`. Read [ACE Music API documentation](https://github.com/AceDataCloud/ACEMusicAPI) and [current pricing](https://platform.acedata.cloud/services/024e09b4-52cf-5e98-a91a-efedf43104c4?utm_source=astrbot&utm_medium=referral&utm_campaign=evergreen).
