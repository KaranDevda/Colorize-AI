<p align="center">
  <img src="docs/media/banner.webp" width="100%" alt="Colorize AI banner: a black-and-white eagle photo next to its colorized version">
</p>

# Colorize AI: black-and-white photo colorization

<p>
  <img src="https://img.shields.io/badge/Python-3-3776ab?style=flat-square&logo=python&logoColor=white" alt="Python 3">
  <img src="https://img.shields.io/badge/OpenCV-DNN-5c3ee8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV DNN">
  <img src="https://img.shields.io/badge/License-MIT-3f8f4a?style=flat-square" alt="License MIT">
</p>

Colorize AI turns a black-and-white photo into a colour one. A short Python script, `b2w.py`, runs the pre-trained Caffe model from *Colorful Image Colorization* (Zhang, Isola and Efros, ECCV 2016) through OpenCV's DNN module. It runs on the CPU and does not train anything: all the learning is in the downloaded weights.

## Sample result

| Input (black and white) | Output (colorized) |
|---|---|
| ![Black-and-white eagle](images/Eagle.jpg) | ![Colorized eagle](images/EagleO.png) |

## Pipeline

```mermaid
flowchart TD
    subgraph sgModel["1. Load the pre-trained model"]
        direction LR
        M1["colorization_deploy_v2.prototxt<br/>network layout"]
        M2["colorization_release_v2.caffemodel<br/>trained weights"]
        M3["pts_in_hull.npy<br/>313 ab colour centres"]
        NET["cv2.dnn network"]
        M1 --> NET
        M2 --> NET
        M3 -->|into layer class8_ab| NET
    end
    subgraph sgPrep["2. Prepare the photo"]
        direction LR
        IMG["Black-and-white photo<br/>cv2.imread"]
        LAB["Scale to 0-1<br/>convert BGR to LAB"]
        PREP["Resize to 224 x 224<br/>keep L, subtract 50"]
        IMG --> LAB --> PREP
    end
    subgraph sgPredict["3. Predict the colour"]
        direction LR
        FWD["net.forward<br/>predicts the a and b channels"]
    end
    subgraph sgRebuild["4. Rebuild the colour image"]
        direction LR
        UP["Resize ab to<br/>the original size"]
        MERGE["Join with the original<br/>full-size L channel"]
        RGB["LAB to BGR<br/>clip, scale to 0-255"]
        SHOW["cv2.imshow<br/>Original and Colorized"]
        UP --> MERGE --> RGB --> SHOW
    end

    sgModel --> sgPredict
    sgPrep --> sgPredict
    sgPredict --> sgRebuild

    classDef cModel fill:#EDE7F6,stroke:#5E35B1,stroke-width:2px,color:#1F1147
    classDef cPrep fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D2A4A
    classDef cPredict fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#4A2C00
    classDef cRebuild fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B3D1E
    class M1,M2,M3,NET cModel
    class IMG,LAB,PREP cPrep
    class FWD cPredict
    class UP,MERGE,RGB,SHOW cRebuild
```

## How it works

A colour photo in **LAB colour space** has three channels: `L` (lightness) and `a`, `b` (colour). A black-and-white photo already contains `L`, so the network only has to predict `a` and `b`. The model treats this as classification over 313 quantized `ab` colours, which tends to give brighter, more plausible colours than predicting the values directly.

Step by step, `b2w.py`:

1. Loads the network with `cv2.dnn.readNetFromCaffe(prototxt, caffemodel)`.
2. Loads the 313 colour cluster centres from `pts_in_hull.npy`, reshapes them to `(2, 313, 1, 1)` and puts them into layer `class8_ab`. It fills layer `conv8_313_rh` with the constant `2.606`.
3. Reads the image, scales it to `0-1` as `float32` and converts it from BGR to LAB.
4. Resizes it to 224 x 224 (the model's input size), keeps the `L` channel and subtracts 50 to centre it.
5. Runs `net.forward()` to get the predicted `a` and `b` channels.
6. Resizes `ab` back to the original image size and joins it with the original full-size `L` channel.
7. Converts LAB back to BGR, clips to `0-1` and scales to an 8-bit image.
8. Shows the original and colorized images in two windows until you press a key. The result is not saved to disk.

## Tech stack

- **Python 3**
- **OpenCV** (`opencv-python`): image I/O, colour conversion and the `cv2.dnn` module that runs the Caffe model
- **NumPy**: array maths
- **Pre-trained Caffe model** files in `models/`. The weights file is stored with **Git LFS**.
- **Mintlify** docs (`docs.json` and the `.mdx` pages) for a documentation site

## Project structure

```text
Colorize-AI/
├── b2w.py                                   # the colorization script
├── images/
│   ├── Eagle.jpg                            # sample black-and-white input
│   ├── EagleO.png                           # its colorized output
│   └── Lion.jpg                             # another sample input
├── models/
│   ├── colorization_deploy_v2.prototxt      # network layout
│   ├── colorization_release_v2.caffemodel   # trained weights, about 129 MB, Git LFS
│   └── pts_in_hull.npy                      # 313 ab colour cluster centres
├── docs.json                                # Mintlify docs config
├── introduction.mdx, installation.mdx, quickstart.mdx,
│   how-it-works.mdx, file-structure.mdx     # Mintlify docs pages
└── LICENSE                                  # MIT
```

## Run it locally

You need Python 3 and [Git LFS](https://git-lfs.com) (without it, the `.caffemodel` file is only a small pointer file and the model will not load).

```bash
git lfs install
git clone https://github.com/KaranDevda/Colorize-AI.git
cd Colorize-AI
python3 -m venv .venv && source .venv/bin/activate
pip install opencv-python numpy
```

`b2w.py` has two hard-coded paths that do not match the repo yet, so fix them once before the first run:

```bash
# 1. The script loads the model from ./model/, but the files are in ./models/
ln -s models model

# 2. The script reads ./images/zidane.jpg, which is not in the repo.
#    Copy the photo you want to colorize to that name:
cp images/Lion.jpg images/zidane.jpg
```

On Windows, copy the `models` folder to `model` instead of making a link. You can also edit the paths at the top of `b2w.py`.

Then run:

```bash
python3 b2w.py
```

It prints `loading models.....` and opens two windows, **Original** and **Colorized**. Press any key to close them.

## Limitations

- The input image path is hard-coded in `b2w.py`; there are no command-line options yet. The `quickstart.mdx` docs page shows an `--image` flag that the script does not support.
- The colorized image is only shown on screen, not written to a file.
- The model guesses plausible colours from what it learned. It cannot know the true colours of an old photo, so results can be off.

## Credits

The network layout, weights and colour cluster centres come from the *Colorful Image Colorization* project by Richard Zhang, Phillip Isola and Alexei A. Efros (ECCV 2016).

## License

[MIT](LICENSE)
