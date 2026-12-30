# Transfer learning with a handful of photos

Classifies 15 similar-looking classes with as few as one labelled photo each. The question is how many labels a pretrained network saves.

![Accuracy by number of labelled photos per class](assets/result.png)

## Results

- One photo per class already reaches 69%. Raw pixels with twenty reach 22%
- Going from 1 to 5 photos adds 20 points. Going from 10 to 20 adds 2
- Fine-tuning gained 0.1 points for about 130 times the training time
- The same network trained from scratch reached 37%

## What is inside

- Learning curve with 10 random draws per point
- Fair control: same network, photos and augmentation
- Occlusion maps, which show the model sometimes uses the background

## Run it

```bash
git clone https://github.com/tusharkhanna575/Advanced-Vision-AI-Fast-Tracking-Image-Classification-with-Transfer-Learning.git
cd Advanced-Vision-AI-Fast-Tracking-Image-Classification-with-Transfer-Learning
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Data and model weights download on the first run and are cached in `~/.cache/genai21`.

| File | What it is |
|---|---|
| `main.ipynb` | The full project |

## Data

15 classes from Caltech-101. Backbone: MobileNetV3-Large.

## Limits

Everyday web photos, close to what the backbone was trained on.

---

Day 9 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).
