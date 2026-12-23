<img src=".github/project-cover.svg" width="100%" alt="BreedAI, with swinging ear tags naming Indian cattle breeds">

# BreedAI

An image classifier that names a cattle or buffalo breed from one photo. It covers 41 breeds, from Gir and Sahiwal to Toda and Vechur, and combines Vision Transformer models.

[Hugging Face Space](https://huggingface.co/spaces/abrar225/BreedAI) · [Licence](LICENSE)

> The hosted Space failed to start when last checked on 23 December 2026, so the live demo may be offline.

## Where the code is

This repository holds the project notes and licence. The working application is in the [Space's files](https://huggingface.co/spaces/abrar225/BreedAI/tree/main): the app, its page, the trained models and sample photos.

To run it yourself, clone the Space. It includes a Dockerfile, and the model files need Git LFS.

```bash
git lfs install
git clone https://huggingface.co/spaces/abrar225/BreedAI
```

## Breeds it covers

Alambadi, Amritmahal, Ayrshire, Banni, Bargur, Bhadawari, Brown Swiss, Dangi, Deoni, Gir, Guernsey, Hallikar, Hariana, Holstein Friesian, Jaffrabadi, Jersey, Kangayam, Kankrej, Kasargod, Kenkatha, Kherigarh, Khillari, Krishna Valley, Malnad Gidda, Mehsana, Murrah, Nagori, Nagpuri, Nili Ravi, Nimari, Ongole, Pulikulam, Rathi, Red Dane, Red Sindhi, Sahiwal, Surti, Tharparkar, Toda, Umblachery and Vechur.

Some of these look very alike. Treat a result as a suggestion and check it with someone who knows the breed.

## Licence

[MIT](LICENSE)
