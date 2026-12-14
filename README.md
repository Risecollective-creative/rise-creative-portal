# Rise Creative Portal

The team's property-reel studio, hosted as a Claude artifact:
https://claude.ai/artifact/ESKsjyytU2oyXPoEEYnDTg

This repo keeps a versioned copy of the portal's code. The live app is the Claude artifact; this copy is for history and backup, not hosting.

## What's in `index.html`

The whole app is one self-contained page:

- **Library**: a folder for each property. It has a "Recently used" and "Not used yet" filter and an "Add whole folder" button for full shoots. On upload, iPhone .MOV and large files are converted to a 1080p MP4 working copy, and each clip is scored for motion, sharpness, light and color.
- **Studio**: auto-cuts A/B/C versions in each brand's measured style and timeline editor.
- **Renderer**: renders in the browser. The fast path decodes clips and encodes the MP4 with WebCodecs, using [Mediabunny](https://mediabunny.dev) (MPL-2.0, loaded from jsDelivr). It is faster than real time on most computers and keeps going in a hidden tab. If the browser can't do that, it falls back to real-time canvas + MediaRecorder recording.
- **AI Gens**: Higgsfield video (Kling 3.0, 3.0 Turbo) and photo models, run on the owner's account. The owner's Team tab shows credit spend per editor.
- **Deliver** and **Styles**.

Data (clips, cuts, styles, team, AI requests, spend) lives in the artifact's shared storage, not in this repo.
