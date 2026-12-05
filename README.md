# AI Bot Crew

A crew of AI bots, running on free and cheap open models, that helps me build and operate my live work.

## Who I am

I'm Lizzy Sims, a self-taught builder and artist from South Africa. I don't hand-code everything. I design the work, then a bot crew helps plan, draft, check, publish, code, and keep costs down.

This repo is a public showcase of that crew. The bot code stays private.

## The crew

| Bot | Job | Models | Where it runs |
| --- | --- | --- | --- |
| PA | Coordinates the crew and daily work | Free open models (Groq, NVIDIA, OpenRouter, Hugging Face) | Hermes, hosted on Railway |
| Content pipeline | Turns ideas into content drafts | Free open models (Groq, NVIDIA, OpenRouter, Hugging Face) | Hermes, hosted on Railway |
| Checker | Reviews drafts before anything goes out | Free open models (Groq, NVIDIA, OpenRouter, Hugging Face) | Hermes, hosted on Railway |
| Publisher | Publishes approved work | Free open models (Groq, NVIDIA, OpenRouter, Hugging Face) | Hermes, hosted on Railway |
| Coder | Helps build and fix site code | Free open models (Groq, NVIDIA, OpenRouter, Hugging Face) | Hermes, hosted on Railway |
| Accountant | Tracks money and costs | Free open models (Groq, NVIDIA, OpenRouter, Hugging Face) | Hermes, hosted on Railway |
| Guy | Daily clipping packs, wiki updates, and routines | Grok Bot | Grok Bot |
| Video renderer | Renders MP4 videos and social stills for Lizzyland | Python service | Railway |

## How it fits together

```mermaid
flowchart TD
    Lizzy[Lizzy] --> PA[PA]
    PA --> Pipeline[Content pipeline]
    PA --> Coder[Coder]
    PA --> Accountant[Accountant]
    Pipeline --> Checker[Checker]
    Checker --> Publisher[Publisher]
    Publisher --> Renderer[Video renderer]
    Renderer --> Out[Lizzyland and social posts]
    Guy[Guy] --> Clips[Clipping packs, wiki, and routines]
```

## Stack

- Hermes, hosted on Railway
- Free open models via Groq, NVIDIA, OpenRouter, and Hugging Face
- Python, including the public [lizzyland-video-renderer](https://github.com/PixelsDojo/lizzyland-video-renderer)
- TypeScript for sites and tools
- Grok Bot for daily clipping, wiki, and routines

## Why

I run this crew on free and cheap open models so I can save credits and still ship. The same approach is what I want to share with unemployed South Africans looking for a clear, proven way to earn online.

## Links

- [lizzyland.xyz](https://lizzyland.xyz)
- [pixelsdojo.xyz](https://pixelsdojo.xyz)
- [github.com/PixelsDojo](https://github.com/PixelsDojo)
- [X @lizzylizzysims](https://x.com/lizzylizzysims)
