# Dementia AI

**An iPad app that scores a hand-drawn Clock Drawing Test with an on-device Core ML model, so anyone can screen for signs of cognitive decline in seconds.**

![Swift](https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0D96F6?logo=swift&logoColor=white)
![Core ML](https://img.shields.io/badge/Core%20ML-000000?logo=apple&logoColor=white)
![Create ML](https://img.shields.io/badge/Create%20ML-000000?logo=apple&logoColor=white)

Built for the **2022 Congressional App Challenge** as a Swift Playgrounds app.

> **Note:** This is a student research prototype. It is a screening aid, not a medical device, and it does not diagnose dementia.

## The problem

More than 55 million people live with dementia, and around 10 million new cases are diagnosed each year. Yet many cases are never formally recognized.

The **Clock Drawing Test (CDT)** is one of the simplest screens for cognitive impairment: the person draws a clock showing "10 past 11", and a clinician scores the drawing. Scoring by hand is slow and subjective, because different raters apply the rules differently. This project automates the scoring with machine learning so the test is fast, consistent and available on a single device.

## How it works

| Take a photo of the drawing | Get a 0–5 score instantly |
|---|---|
| <img src="Dementia-AI.playground/Resources/instructionsCamera.png" width="260" alt="Camera instructions screen"> | <img src="Dementia-AI.playground/Resources/instructionsResults.png" width="260" alt="Results screen showing a score"> |

1. **Draw.** The user draws an analog clock reading 11:10 on white paper.
2. **Capture.** The app opens the iPad camera and the user photographs the drawing.
3. **Check the photo.** A quick brightness check on the image's average colour rejects photos where the paper is not clearly in view.
4. **Score.** The photo goes to `CDTClassifier`, a Core ML image classifier, which returns an ordinal score from **0** (not recognizable) to **5** (accurate clock).
5. **Explain.** The app shows the score with a plain-language interpretation of what it means.

Everything runs **on the device**. No network connection is needed and no health data leaves the iPad.

## The model

| Component | Design |
|---|---|
| Training data | Clock drawings from the **National Health and Aging Trends Study (NHATS)**, 2011–2019, a study of Medicare beneficiaries aged 65+ funded by the National Institute on Aging |
| Task | 6-class image classification: ordinal CDT score 0–5 (instead of a simple normal/abnormal label) |
| Tooling | Trained with Apple **Create ML**, exported to **Core ML** |
| Architecture | Apple Vision feature-print extractor followed by a logistic-regression classifier |
| Input | Colour image, 299 × 299 or larger |
| Output | Predicted score plus a probability for each class |

Using a 0–5 scale rather than pass/fail gives more detail about the severity of impairment, which helps with spotting mild cognitive dysfunction.

## Tech stack

- **Swift** and **SwiftUI** for the interface (intro, step-by-step instructions, results)
- **UIKit** `UIImagePickerController` for the camera
- **Core ML** for on-device inference, with `CVPixelBuffer` conversion of the captured photo
- **Create ML** for training the classifier
- **Swift Playgrounds** as the app container

## Running it

1. Download or clone this repository.
2. Open `Dementia-AI.playground` in **Swift Playgrounds** on an iPad (or in Xcode).
3. Run the playground and follow the on-screen instructions. The camera step needs a real device.

## Repository structure

```
Dementia-AI.playground/
├── Pages/Dementia-AI.xcplaygroundpage/Contents.swift   # Entry point and project write-up
├── Sources/
│   ├── BeginningViews.swift     # Home, introduction and instruction screens
│   ├── CDTCameraView.swift      # Camera capture, photo check and model inference
│   ├── CDTResultsView.swift     # Score display and interpretation
│   └── CDTClassifier.swift      # Generated Core ML model interface
└── Resources/
    ├── CDTClassifier.mlmodel    # Trained Create ML model
    └── *.png                    # Instruction and reference images
```

## Credits

- NHATS public clock drawing image dataset
- Shulman, K. I., Shedletsky, R. & Silver, I. L. "The challenge of time: clock-drawing and cognitive function in the elderly." *International Journal of Geriatric Psychiatry* 1, 135–140 (1986).

## License

The [MIT License](LICENSE) covers the source code only, not the NHATS data, images or trained model.

## Author

**Tanay Panja** · [tpanja.github.io](https://tpanja.github.io) · [GitHub](https://github.com/tpanja)
