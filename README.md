# COCHLEA

**Sound, decomposed. Creativity, amplified.**

An open-source, real-time audio analysis toolkit for TouchDesigner.

---

## Overview

Cochlea is an audio analysis component designed for audiovisual artists, creative technologists and researchers working with sound-driven systems.

Named after the sensory structure of the inner ear, Cochlea decomposes incoming audio into meaningful signals, allowing artists to explore the underlying structure of sound beyond conventional amplitude-based audio reactivity.

Rather than prescribing how sound should be visualised, Cochlea provides a foundation upon which your own audiovisual language can be built.

**You provide the sound. Cochlea extracts the information. You decide what emerges.**

## Features

Cochlea organises audio analysis into four complementary domains:

| Domain | Description |
|---|---|
| Spectral | Analyse the frequency distribution and spectral characteristics of sound. |
| Tonal | Explore the pitch-related and harmonic properties of audio. |
| Rhythm | Extract information about the temporal and rhythmic structure of sound. |
| Loudness | Measure signal intensity and dynamic variation. |

- Real-time audio analysis.
- Native TouchDesigner integration.
- Accessible CHOP signals for parameter modulation.
- Modular architecture for creative experimentation.
- Designed for integration into existing audiovisual networks.
- Free and open source.

## Installation

1. Download the Cochlea `.tox` component from the Releases section of this repository.
2. Open your TouchDesigner project.
3. Drag and drop the component into your network.
4. Connect your audio source.
5. Explore the available analysis channels and map them to parameters within your project.

## Getting Started

Cochlea can be integrated into a wide variety of audio-driven workflows.

```text
Audio Input
     |
     v
  COCHLEA
     |
     +-- Spectral
     +-- Tonal
     +-- Rhythm
     +-- Loudness
     |
     v
Creative System
```

Analysis signals can be selected, remapped, filtered and combined using standard TouchDesigner CHOP operators.

For example:

- Map spectral centroid to the colour temperature of a particle system.
- Use spectral spread to influence spatial dispersion.
- Map RMS loudness to the intensity of a light source.
- Use rhythmic information to drive temporal changes in generative geometry.

These are starting points, not prescriptions. The relationship between sound and image is yours to define.

## Applications

Cochlea is designed for:

- Generative audiovisual art
- Live visual performances and VJing
- Interactive installations
- Audio-reactive particle systems
- Procedural animation
- Experimental music visualisation
- Sound-driven simulations
- Creative research and education

## Philosophy

Sound is more than amplitude.

It contains structure, relationships, rhythms, textures and patterns that unfold across time and frequency.

Cochlea was developed to make these properties accessible as creative material, bridging signal processing and artistic expression.

The objective is not simply to make visuals react to music, but to enable audiovisual systems that respond to its underlying organisation.

## Contributing

Contributions are welcome.

Whether you are an artist, developer, researcher or curious experimenter, you can contribute through:

- Bug reports
- Feature suggestions
- Performance improvements
- Additional analysis methods
- Documentation
- Example projects

If you create something using Cochlea, I would love to see it.

## Support

If you find Cochlea useful, consider starring this repository, sharing it with other artists or supporting its continued development.

Your support helps make future creative tools possible.

## Author

Developed by **bnsh_av**.

Independent exploration at the intersection of science, technology and audiovisual art.

Instagram: [@bnsh_av](https://www.instagram.com/bnsh_av/)

## License

See the LICENSE file for licensing terms.

