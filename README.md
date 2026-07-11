# 🖱️ AI Virtual Mouse

Control your computer mouse using hand gestures powered by **Python**, **OpenCV**, and **MediaPipe**. This project uses real-time webcam input to detect hand landmarks and translate finger movements into mouse actions without requiring a physical mouse.

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Tracking-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📌 Features

- 🖐️ Real-time hand tracking using MediaPipe
- 🖱️ Control the mouse cursor using hand movements
- 👆 Gesture-based mouse click detection
- ⚡ Smooth cursor movement
- 📷 Works with a standard webcam
- 💻 Simple Python implementation

---

## 🛠️ Technologies Used

- Python 3.8+
- OpenCV
- MediaPipe
- AutoPy
- NumPy

---

## 📂 Project Structure

```
AI-Virtual-Mouse/
│
├── AiVirtualMouseProject.py
├── HandTrackingModule.py
├── Output/
├── README.md
└── LICENSE.md
```

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Ruban-Edward/AI-Virtual-Mouse.git
cd AI-Virtual-Mouse
```

### 2. Install Python

Download and install **Python 3.8 or later**

https://www.python.org/downloads/

### 3. Install Required Libraries

```bash
pip install opencv-python mediapipe autopy numpy
```

---

## ▶️ Run the Project

Run the main file:

```bash
python AiVirtualMouseProject.py
```

Make sure your webcam is connected and accessible.

---

## 🖼️ Output

### 🖱️ Cursor Movement

![Cursor Movement](Output/for-moving.png)

---

### ✋ Stable Hand Detection

![Stable Hand](Output/stable.png)

---

### 👆 Selection Gesture

![Selection Gesture](Output/to-select.png)

---

## 🖐️ Gesture Controls

| Gesture | Action |
|----------|--------|
| ☝️ Index Finger Up | Move Cursor |
| 👍 Thumbs up | Select / Click |
| ✋ Hand Tracking | Detects hand landmarks in real time |

> Gesture behavior may vary depending on your implementation.

---

## ⚙️ How It Works

1. Captures live video from the webcam.
2. Detects hand landmarks using MediaPipe.
3. Tracks fingertip positions.
4. Maps hand movement to screen coordinates.
5. Controls the system mouse using AutoPy.
6. Recognizes gestures to perform mouse actions.

---

## 📦 Dependencies

Install the required libraries:

```bash
pip install opencv-python
pip install mediapipe
pip install autopy
pip install numpy
```

---

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push to your branch

```bash
git push origin feature-name
```

5. Open a Pull Request

---

## 👨‍💻 Author

**Ruban Edward**

GitHub: https://github.com/Ruban-Edward

---

## 📄 License

This project is licensed under the **MIT License**.

See the `LICENSE.md` file for more information.

---

## ⭐ Show Your Support

If you found this project useful, consider giving it a ⭐ on GitHub!
