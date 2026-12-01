# Bird Species Description and Image Generation Assistant

Generative AI ESE project (Intermediate), domain: Wildlife.

**Student:** Ashitha S Raj (2548444)

## Personal parameters

| Parameter | Value |
|---|---|
| R (last 4 digits) | 8444 |
| Seed | 8444 |
| Top-k | 10 |
| Fine-tuning learning rate | 5e-5 |
| Image resolution | 32 px |
| GAN latent dimension | 128 |
| VAE beta (KL weight) | 2.0 |
| Diffusion steps T | 250 |
| Noise schedule | cosine |
| Training images N | 1200 |
| Twist | 4: prompt engineering |

## Species

Cardinal, American Goldfinch, Indigo Bunting, White Pelican, White necked Raven,
Painted Bunting, Mallard, Horned Puffin

## Data

The notebook downloads the data; it is not stored in this repository.

- Images: CUB-200-2011 (Wah et al., 2011), from CaltechDATA
- Captions: Reed et al., CVPR 2016, https://github.com/reedscot/cvpr2016

## How to run

Open `Notebooks/Bird_Species_Description_and_Image_GenAi.ipynb` in Google Colab, select a T4 GPU runtime and run all cells.

## Progress

- [x] Personal parameters and dataset download
- [ ] Text generation and understanding
- [ ] Image generation and analysis
- [ ] Twist 4
- [ ] Integration app
- [ ] Model card and report
