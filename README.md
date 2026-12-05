# 🎸 AI Guitar Tutor: Real-Time Chord Recognition and Finger-Placement Feedback

A computer vision system that watches a guitarist's fretting hand through a webcam. It recognises which chord is being played **and checks whether the fingers are placed correctly**, giving beginners instant feedback.

It uses **MediaPipe** to track 21 hand landmarks, turns them into a 42-number feature vector, and classifies the frame with a **Random Forest** trained on a custom dataset our team collected.

**Final-year capstone project, B.Tech Computer Science, MIT-WPU.** Original team repository: [Nimath9/Capstone_project](https://github.com/Nimath9/Capstone_project).

---

## ✨ What it does

- 📷 **Live webcam hand tracking**: MediaPipe detects the hand and draws all 21 landmarks in real time.
- 🎵 **Chord recognition**: identifies 6 open chords: **A, Am, C, D, E, G**.
- ✅❌ **Placement check**: for every chord, tells you whether the finger placement is **correct** or **wrong** (12 classes in total).
- 📊 **On-screen feedback**: shows the chord, Correct/Wrong status (green/red), model confidence, session time, a correct-placement streak, session accuracy and a progress bar.
- 🗂️ **Data collection tool**: label a chord, press `s` to save hand samples, and build your own dataset.

## 🧠 How it works

```
Webcam frame ──► OpenCV (flip, BGR→RGB)
             ──► MediaPipe Hands → 21 landmarks (x, y)
             ──► 42-feature vector
             ──► StandardScaler + Random Forest (500 trees)
             ──► Chord + Correct/Wrong + confidence
             ──► OpenCV overlay (status, streak, session accuracy)
```

| Step | Details |
|---|---|
| Hand detection | MediaPipe Hands, 1 hand, detection/tracking confidence 0.7 |
| Features | (x, y) of all 21 landmarks = **42 features** per frame |
| Labels | `A`, `A_wrong`, `Am`, `Am_wrong`, `C`, `C_wrong`, `D`, `D_wrong`, `E`, `E_wrong`, `G`, `G_wrong` |
| Model | scikit-learn `Pipeline`: `StandardScaler` → `RandomForestClassifier(n_estimators=500, max_depth=15, class_weight="balanced")` |
| Split | 80% train / 20% test, stratified by class, `random_state=42` |

## 📈 Results

**Dataset:** 376 labelled hand samples across 12 classes (26–46 per class), collected by our team with `sample_collection.ipynb`.

**Test accuracy: 88.16%** on 76 held-out samples (macro F1 = 0.87).

| Class | Precision | Recall | F1 | | Class | Precision | Recall | F1 |
|---|---|---|---|---|---|---|---|---|
| A | 0.86 | 1.00 | 0.92 | | A_wrong | 1.00 | 0.60 | 0.75 |
| Am | 0.89 | 0.89 | 0.89 | | Am_wrong | 1.00 | 1.00 | 1.00 |
| C | 0.83 | 0.71 | 0.77 | | C_wrong | 0.75 | 1.00 | 0.86 |
| D | 1.00 | 0.71 | 0.83 | | D_wrong | 0.71 | 1.00 | 0.83 |
| E | 0.88 | 1.00 | 0.93 | | E_wrong | 0.80 | 0.80 | 0.80 |
| G | 1.00 | 1.00 | 1.00 | | G_wrong | 1.00 | 0.83 | 0.91 |

The full classification report and confusion matrix are in `train_final_model.ipynb`.

## 🗂️ Repository contents

| File | Purpose |
|---|---|
| `sample_collection.ipynb` | Opens the webcam and saves labelled 42-feature samples to `<label>_dataset.csv` (press `s` to save, `q` to quit) |
| `landmark_testing.ipynb` | Quick check that MediaPipe tracking works; prints fingertip positions relative to the wrist |
| `FinalDataset1.xlsx` | Combined dataset of all chord samples (42 features + label) |
| `train_final_model.ipynb` | Trains and evaluates the model, then saves `final_guitar_model.pkl` |
| `final_guitar_model.pkl` | Trained model (scaler + Random Forest) |
| `run_final_model1.ipynb` | **Main app**: live webcam chord and placement feedback |

## 🚀 How to run

You need **Python 3.10** and a **webcam**. The model was trained with scikit-learn 1.7.2, so install that exact version to load `final_guitar_model.pkl`.

### 1. Clone and set up

```bash
git clone https://github.com/gayatrispawar2205/AI-Guitar-Tutor.git
cd AI-Guitar-Tutor
```

**With conda (recommended):**
```bash
conda create -n capstone_guitar python=3.10 -y
conda activate capstone_guitar
pip install mediapipe==0.10.14 opencv-python scikit-learn==1.7.2 pandas numpy openpyxl joblib jupyter
```

**Or with venv:**
```bash
python3.10 -m venv venv
# Windows: venv\Scripts\activate     macOS/Linux: source venv/bin/activate
pip install mediapipe==0.10.14 opencv-python scikit-learn==1.7.2 pandas numpy openpyxl joblib jupyter
```

> Use `mediapipe==0.10.14` (or another version that still includes `mp.solutions.hands`). Some newer releases have removed this legacy API.

### 2. Run the live tutor

```bash
jupyter notebook run_final_model1.ipynb
```
Run the cell, allow camera access, and hold a chord shape in front of the webcam. Press **`q`** in the video window to quit.

### 3. (Optional) Collect your own data and retrain

1. Open `sample_collection.ipynb`, set `label = "C"` (or `"C_wrong"`, etc.) and run it. Press **`s`** to save a sample and **`q`** to finish. Repeat for every label.
2. Merge the generated CSV files into one sheet with the label in the last column, and save it as `FinalDataset1.xlsx`.
3. Run `train_final_model.ipynb` to retrain and overwrite `final_guitar_model.pkl`.

**Tips for good results:** keep your whole fretting hand in view, use even lighting, and stay at a similar distance from the camera as during data collection.

## ⚠️ Limitations and future work

- **Small dataset (376 samples)**: more samples from more players would make the model more robust.
- **Random frame-level split**: train and test samples can come from the same person and session, so accuracy on a brand-new player may be lower. A person-wise split would be a stricter test.
- **2-D landmarks only**: the features use raw (x, y) image positions, so they depend on where the hand sits in the frame. Normalising relative to the wrist and hand size, or adding MediaPipe's z-depth, could help.
- **Fretting hand only**: the system doesn't see the strings or frets directly, and doesn't analyse sound.
- **Next steps**: more chords, audio-based verification, a person-wise evaluation, and a web or mobile front end.

## 🛠️ Tech stack

Python · OpenCV · MediaPipe · scikit-learn · Pandas · NumPy · Joblib · Jupyter

## 👥 Team

- Atharv Nimbalkar
- Gayatri Pawar
- Yashkumar Hiwale
- Rujul Nilawar
