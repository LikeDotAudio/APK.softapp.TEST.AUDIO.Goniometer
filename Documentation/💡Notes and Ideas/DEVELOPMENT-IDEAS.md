# Development ideas: TEST.AUDIO.Goniometer

Visible in the code and history. Not a plan; roadmap items live only in the monorepo's root `roadmap.htm`.

- **One instrument, one repo**, split from SPOG's `meter-input`.
- **Built-in demonstrations.** The generator buttons make the page self-explaining without a signal chain.
- **A shape and a number together.** The correlation readout backs up what the eye sees.
- **A reserved topic.** `APK.audio/Test/Goniometer` is declared; a correlation figure is the natural thing to send there. No code sends it.
- **Axis convention.** The labels follow the broadcast convention (L upper left); the mapping in `drawGonio` mirrors it. The labels show which convention the page intends.
