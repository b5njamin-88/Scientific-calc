# SciCalc Slate — Cool/Minimal Professional Scientific Calculator

A visual variant of **SciCalc**, restyled with a minimal, professional aesthetic: cool light-gray background, charcoal-navy/steel-blue accents, flat outlined buttons (thin borders instead of filled backgrounds), and a vertical side rail for mode switching.

Same underlying math engine and full feature set as the base SciCalc app — Basic, Scientific (trig/hyperbolic/log/factorial/nPr/nCr), Matrix (2×2–4×4), and Statistics modes — just a different look.

- **Package:** `com.example.scicalcslate`
- **Palette:** Cool light gray background (`#EDEFF2`), charcoal navy (`#2F3B52`), steel blue (`#4A6FA5`), slate gray-blue (`#5B7083`)
- **Layout signature:** Vertical side rail (left edge) with single-letter mode badges, flat bordered buttons throughout

See the base SciCalc README for full architecture details, build instructions, and feature list — this project shares the identical `engine/` package (expression parser, matrix math, statistics) and only the `ui/` layer and theme were changed.

## Build & Run
Same as base SciCalc: open in Android Studio, let Gradle sync, run on an emulator or device (min SDK 24).
