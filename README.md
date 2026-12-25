# 🔄 Stereo Audio Goniometer & Lissajous Phase Scope (`TEST.AUDIO.Goniometer`)

> **Category**: Test & Measurement · Audio Scopes
> **Launcher manifest**: [`display.json`](./display.json)
> **Standalone entrypoint**: [`index.html`](./index.html)

X-Y stereo phase display plotting Left vs Right audio signals with M/S orthogonal axes to inspect stereo width and mono compatibility.

---

## 🏛 Architecture & Philosophy

This application is split out of the SPOG test bench (`meter-input`) as an independent Softapp: one static page with three built-in phase sources, microphone and file inputs. It puts nothing on the bus.

**Remote repository**: `https://github.com/LikeDotAudio/APK.softapp.TEST.AUDIO.Goniometer.git`

---

## 🧪 Smoke Tests

```bash
npm test
```

## 📚 Documentation
- [Manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) — operate the page (Simplified Technical English), with screenshot.
- [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md) — every interface the code keeps.
- [Character](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md) — the voice of the code.
- [Ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md) — design directions.
- Philosophy & Principles: [Documentation/🏛Philosophy/PRINCIPLES.md](Documentation/🏛Philosophy/PRINCIPLES.md)
- Architecture & Artifacts: [Documentation/🧩Manual and Artifacts/ARCHITECTURE.md](Documentation/🧩Manual%20and%20Artifacts/ARCHITECTURE.md)
- Delivery & Publishing: [Documentation/🌍Publishing/DELIVERY.md](Documentation/🌍Publishing/DELIVERY.md)
