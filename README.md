# BrainSounds

Code, paper and project website for **Direct Conditioning of Audio Diffusion Transformers on fMRI Reveals Cortical Contributions to Sound Reconstruction**.

Matteo Ciferri, Tonio Weidler, Matteo Ferrante, Nicola Toschi, Elia Formisano · NeurIPS 2026

[Website](https://fidelioc55.github.io/brainSounds-website/) · [arXiv](https://arxiv.org/abs/2611.12603) · [OpenReview](https://openreview.net/forum?id=OlCa72ym7P) · [PDF](paper/brainsounds.pdf) · [Code](code/)

In the paper, the method is called **MAAS** (Multi-Area Auditory Synthesis).

## Repository structure

| Path | Contents |
| --- | --- |
| [`code/`](code/) | Training, decoding, ablation and evaluation code, with its own [README](code/README.md) |
| [`paper/`](paper/) | Copy of the paper; the latest version is on [arXiv](https://arxiv.org/abs/2611.12603) |
| `index.html` | Website text, authors and affiliations, audio examples, figures and links |
| `style.css` | Website layout, colors, and desktop and mobile rules |
| `script.js` | Filters, audio playback, spectrogram sync, animations and figure zoom |
| `audio_see/`, `denoise_gifs/`, `images/` | Website audio, video, animations and figures |

The website is served from the root of this repository, so keep `index.html` and its assets where they are.

## Data

The 7T fMRI dataset is available on [Dryad](https://doi.org/10.5061/dryad.0p2ngf258). It is not included in this repository.

## Citation

```bibtex
@inproceedings{ciferri2026direct,
  title     = {Direct Conditioning of Audio Diffusion Transformers on {fMRI} Reveals Cortical Contributions to Sound Reconstruction},
  author    = {Ciferri, Matteo and Weidler, Tonio and Ferrante, Matteo and Toschi, Nicola and Formisano, Elia},
  booktitle = {40th Conference on Neural Information Processing Systems (NeurIPS 2026)},
  year      = {2026},
  url       = {https://openreview.net/forum?id=OlCa72ym7P},
  note      = {arXiv:2611.12603}
}
```
