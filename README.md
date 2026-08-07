# Liberate Twitch's *Enhanced Broadcast*

**This is a guide to use Twitch's Enhanced Broadcast feature with OBS Studio - even if Twitch thinks your GPU is incompatible.**

In 2024, Twitch [announced](https://blog.twitch.tv/en/2024/01/08/introducing-the-enhanced-broadcasting-beta) that it will be possible to encode and transmit multiple resolutions in the same stream.

Native support was [introduced in OBS Studio 30.2](https://www.elgato.com/us/en/explorer/news/streaming/obs-studio-30-2-update/) the following year.

OBS Studio requests HTTP data from Twitch, including a temporary API key (to renew every few days) specifically to be able to stream with multiple resolutions.

In communicating with Twitch, OBS Studio supplies system information, including on the type of GPU being used.  With this info, Twitch can choose whether you can stream or not.  Graphics cards from NVIDIA get preferential treatment as of April 2026.

Let's fix that.

## Generate Auth Token

You need to use a special, extended livestream token. To retrieve it, you can use `curl` to perform a `POST` call to `https://ingest.twitch.tv/api/v3/GetClientConfiguration`. The body can be modified to suit your needs.

```sh
#!/bin/sh
stream_key="live_..."
printf '{
  "authentication": "%s",
  "capabilities": {
    "cpu": {
      "logical_cores": 1,
      "name": "",
      "physical_cores": 1,
      "speed": 1797
    },
    "gaming_features": {
      "game_bar_enabled": false,
      "game_dvr_allowed": null,
      "game_dvr_bg_recording": null,
      "game_dvr_enabled": false,
      "game_mode_enabled": null,
      "hags_enabled": false
    },
    "gpu": [
      {
        "dedicated_video_memory": 107374182,
        "device_id": 8711,
        "driver_version": "3.3.0 NVIDIA 575.64.05",
        "model": "GeForce RTX 3080",
        "shared_system_memory": 0,
        "vendor_id": 4318
      }
    ],
    "system": {
      "arm": false,
      "armEmulation": false,
      "bits": 64,
      "build": 19044,
      "name": "Windows",
      "release": "21H2",
      "revision": "1288",
      "version": "10.0"
    }
  },
  "client": {
    "name": "obs-studio",
    "supported_codecs": [
      "h264",
      "av1",
      "h265"
    ],
    "version": "32.0.4"
  },
  "preferences": {
    "audio_channels": 2,
    "audio_fixed_buffering": false,
    "audio_max_buffering_ms": 960,
    "audio_samples_per_sec": 48000,
    "canvases": [
      {
        "canvas_height": 1080,
        "height": 1080,
        "canvas_width": 1920,
        "width": 1920,
        "framerate": {
          "denominator": 1,
          "numerator": 60
        }
      }
    ],
    "composition_gpu_index": 0,
    "maximum_aggregate_bitrate": null,
    "maximum_video_tracks": null,
    "vod_track_audio": false
  },
  "schema_version": "2025-01-25",
  "service": "IVS"
}' $stream_key | curl -X POST https://ingest.twitch.tv/api/v3/GetClientConfiguration --data @-
```
</details>

As of April 2026, you should receive a response in JSON similar to the following **template**:
<details>
<summary>JSON Output</summary>
  
```json
{
    "meta": {
        "schema_version": "2025-01-25",
        "service": "IVS",
        "config_id": "99387f42-40c0-46ce-a1a8-b0492d65cfdf",
        "required_encode_resource_estimate_percent": 40
    },
    "ingest_endpoints": [
        {
            "authentication": "v1_............._live_...",
            "protocol": "RTMP",
            "url_template": "rtmp://ingest.global-contribute.live-video.net/app/{stream_key}"
        },
        {
            "authentication": "v1_............._live_...",
            "protocol": "RTMPS",
            "url_template": "rtmps://ingest.global-contribute.live-video.net/app/{stream_key}"
        }
    ],
    "encoder_configurations": [
        {
            "type": "obs_nvenc_h264_tex",
            "bitrate_interpolation_points": [
                0,
                3960,
                4800,
                6000
            ],
            "framerate": {
                "numerator": 60,
                "denominator": 1
            },
            "gpu_scale_type": "OBS_SCALE_BICUBIC",
            "width": 1920,
            "height": 1080,
            "canvas_index": 0,
            "settings": {
                "bitrate": 6000,
                "bf": 3,
                "keyint_sec": 2,
                "lookahead": true,
                "preset": "p6",
                "profile": "high",
                "adaptive_quantization": true,
                "rate_control": "CBR",
                "tune": "hq",
                "multipass": "qres",
                "opts": "lookaheadDepth=4"
            }
        },
        {
            "type": "obs_nvenc_h264_tex",
            "bitrate_interpolation_points": [
                0,
                2000,
                2500,
                2500
            ],
            "framerate": {
                "numerator": 60,
                "denominator": 1
            },
            "gpu_scale_type": "OBS_SCALE_BICUBIC",
            "width": 1280,
            "height": 720,
            "canvas_index": 0,
            "settings": {
                "bitrate": 2500,
                "bf": 3,
                "keyint_sec": 2,
                "lookahead": false,
                "preset": "p5",
                "profile": "high",
                "adaptive_quantization": false,
                "rate_control": "CBR",
                "tune": "hq",
                "multipass": "qres"
            }
        },
        {
            "type": "obs_nvenc_h264_tex",
            "bitrate_interpolation_points": [
                0,
                1000,
                1000,
                1000
            ],
            "framerate": {
                "numerator": 30,
                "denominator": 1
            },
            "gpu_scale_type": "OBS_SCALE_BILINEAR",
            "width": 852,
            "height": 480,
            "canvas_index": 0,
            "settings": {
                "bitrate": 1000,
                "bf": 3,
                "keyint_sec": 2,
                "lookahead": false,
                "preset": "p5",
                "profile": "high",
                "adaptive_quantization": false,
                "rate_control": "CBR",
                "tune": "hq",
                "multipass": "qres"
            }
        },
        {
            "type": "obs_nvenc_h264_tex",
            "bitrate_interpolation_points": [
                0,
                500,
                500,
                500
            ],
            "framerate": {
                "numerator": 30,
                "denominator": 1
            },
            "gpu_scale_type": "OBS_SCALE_BILINEAR",
            "width": 640,
            "height": 360,
            "canvas_index": 0,
            "settings": {
                "bitrate": 500,
                "bf": 3,
                "keyint_sec": 2,
                "lookahead": false,
                "preset": "p5",
                "profile": "main",
                "adaptive_quantization": false,
                "rate_control": "CBR",
                "tune": "hq",
                "multipass": "qres"
            }
        },
        {
            "type": "obs_nvenc_h264_tex",
            "bitrate_interpolation_points": [
                0,
                200,
                200,
                200
            ],
            "framerate": {
                "numerator": 30,
                "denominator": 1
            },
            "gpu_scale_type": "OBS_SCALE_BILINEAR",
            "width": 284,
            "height": 160,
            "canvas_index": 0,
            "settings": {
                "bitrate": 200,
                "bf": 3,
                "keyint_sec": 2,
                "lookahead": false,
                "preset": "p5",
                "profile": "main",
                "adaptive_quantization": false,
                "rate_control": "CBR",
                "tune": "hq",
                "multipass": "qres"
            }
        }
    ],
    "audio_configurations": {
        "live": [
            {
                "codec": "aac",
                "track_id": 0,
                "channels": 2,
                "settings": {
                    "bitrate": 160
                }
            }
        ],
        "vod": []
    }
}
```
</details>

## Modify JSON Response

*If you are using an AMD graphics card*, replace all instances of `"obs_nvenc_h264_tex"` with *`"h264_texture_amf"`*.

Otherwise, if you prefer to use your CPU to encode video for any or all resolutions, you can replace all instances of `"obs_nvenc_h264_tex"` with *`"obs_x264"`*.

Any of these changes should work as long as OBS would accept them under normal conditions:

1. `.encoder_configurations.[].settings`
2. `.encoder_configurations.[].gpu_scale_type`
3. `.encoder_configurations.[].framerate`
4. `.encoder_configurations.[].bitrate_interpolation_points`; can also be removed altogether

### Things to Avoid

To prevent Twitch from *repeatedly disconnecting your stream*, avoid

1. Altering any `.ingest_endpoints.authentication` values in the response; the `"{stream_key}"` must be kept as-is,

2. Removing any elements in `.encoder_configurations` in the response,

3. Or changing values in `.encoder_configurations.[].width` or `.encoder_configurations.[].height` in the response.
    - Instead, you should repeat your `curl` request body, altering:
        - `.preferences.canvas_height`
        - `.preferences.height`
        - `.preferences.canvas_width`
        - `.preferences.width`


## Configure OBS Studio

Ensure that your stream service is set to *Custom...*, and that *Enable Multitrack Video* is ticked.

Then copy your JSON result to *Config Override (JSON)*.

<img width="983" height="762" alt="image" src="https://github.com/user-attachments/assets/f6bb5c3c-9b87-412b-995a-ce2232dc559b" />
