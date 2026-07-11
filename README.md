# 🖱️ AI Virtual Mouse

Control your computer mouse using hand gestures powered by **Python**, **OpenCV**, and **MediaPipe**. This project uses real-time webcam input to detect hand landmarks and translate finger movements into mouse actions without requiring a physical mouse.

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Tracking-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📌 Features

- 🖐️ Real-time hand tracking using MediaPipe
- 🖱️ Control mouse cursor with finger movement
- 👆 Gesture-based mouse clicking
- ⚡ Smooth and responsive cursor movement
- 📷 Uses a standard webcam
- 💻 Cross-platform Python implementation

---

## 🛠️ Built With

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
├── LICENSE.md
├── README.md
└── requirements.txt (optional)
```

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Ruban-Edward/AI-Virtual-Mouse.git
cd AI-Virtual-Mouse
```

---

### 2. Install Python

Download and install **Python 3.8 or later**

https://www.python.org/downloads/

---

### 3. Install Required Libraries

```bash
pip install opencv-python mediapipe autopy numpy
```

Or install individually:

```bash
pip install opencv-python
pip install mediapipe
pip install autopy
pip install numpy
```

---

## ▶️ Run the Project

Execute the main Python file:

```bash
python AiVirtualMouseProject.py
```

Allow your webcam access when prompted.

---

## 🖐️ Gesture Controls

| Gesture | Action |
|----------|--------|
| Index Finger Up | Move Mouse Cursor |
| Index + Middle Finger | Click / Interaction *(depending on implementation)* |
| Other Gestures | Extendable for custom actions |

> The available gestures may vary depending on your implementation.

---

## ⚙️ How It Works

1. Captures live video from the webcam.
2. Detects hand landmarks using **MediaPipe Hands**.
3. Tracks fingertip positions.
4. Maps finger movement to screen coordinates.
5. Uses **AutoPy** to control the operating system's mouse.
6. Recognizes gestures for mouse actions.

---

## 📦 Dependencies

- OpenCV
- MediaPipe
- AutoPy
- NumPy

Install all dependencies using:

```bash
pip install -r requirements.txt
```

or

```bash
pip install opencv-python mediapipe autopy numpy
```

---

## 📸 Demo

You can add screenshots or GIFs here.

Example:

```
assets/demo.gif
assets/screenshot.png
```

---

## 💡 Future Improvements

- Right Click
- Double Click
- Drag and Drop
- Scroll Gesture
- Volume Control
- Brightness Control
- Multi-hand Support
- Gesture Customization

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new feature branch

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

GitHub:
https://github.com/Ruban-Edward

---

## 📄 License

This project is licensed under the MIT License.

See the **LICENSE.md** file for details.

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!

It helps others discover the project and motivates future improvements.
