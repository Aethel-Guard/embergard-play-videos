# Embergard — Play policy declaration videos

Short screen recordings (1080×2340, H.264) supporting the Google Play declarations for
`com.embergard.app`. Each video shows the user-visible feature that needs the
declared capability, and a persistent status notification where applicable —
with text overlays carrying the declaration text itself.

| File | Declaration | Declared use case |
|------|-------------|-------------------|
| ✅ `fgs_special_use_mesh.mp4` | FOREGROUND_SERVICE_SPECIAL_USE (subtype `mesh_coordination`) | Hunter Mesh background coordination — the Protect toggle enabled on camera and the persistent foreground notification the user sees while peers coordinate. |
| ✅ `fgs_special_use_dpi.mp4` | FOREGROUND_SERVICE_SPECIAL_USE (EmbergardVpnService, BIND_VPN_SERVICE) | Deep packet inspection for PII exfiltration prevention — the Protect screen toggle, the SYSTEM VPN consent dialog ("Connection request"), and the active-protection notification. |
| ✅ `fgs_special_use_model.mp4` | FOREGROUND_SERVICE_SPECIAL_USE (ModelLoadForegroundService) | Protects the on-device AI model load from the low-memory killer while large GGUF files are mapped — shows the AI model screen and the load/progress notification. |
| ✅ `fgs_microphone.mp4` | FOREGROUND_SERVICE_MICROPHONE | Voice analysis for deepfake/scam-call detection — the in-app permission grant ("While using the app"), the Deepfake Detection toggle, and the monitoring notification. |

## Production notes
- Recorded on a Samsung S24 (1080×2340) with `adb screenrecord`; overlays composited with ffmpeg `drawtext`.
- All flows run on-device. No user data leaves the phone. Model downloads come from our own GitHub Releases + embergard.app CDN only.
- The microphone FGS is started by the user (Deepfake Detection toggle) and stops when disabled; VPN FGS is armed by the user from Protect; the model-load FGS runs only while a model file is mapped.
