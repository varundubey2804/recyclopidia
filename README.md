# ♻️ Recyclopedia

A web app that uses computer vision to identify everyday objects from an image and tell you whether they are **Recyclable**, **Non-Recyclable** or **Organic**. Upload or capture a photo, and the app returns the detected objects, their classification, and an annotated image with colour-coded bounding boxes.

**Live demo:** [recyclopedia-xi.vercel.app](https://recyclopedia-xi.vercel.app)

---

## 📌 Overview

Many people are unsure where a particular item belongs. Recyclopedia takes an image, runs object detection on it, and maps each detected object to a waste category so users can dispose of items correctly.

## ✨ Features

- 📷 Detect up to 5 objects per image with a confidence threshold of 0.5
- ♻️ Classify each object as Recyclable, Non-Recyclable, Organic or Unknown
- 🎨 Annotated output image with colour-coded bounding boxes
- ⚡ Lightweight on-device model (EfficientDet-Lite0), no external AI API needed
- 🌐 Separate frontend and backend, deployed independently

### Colour legend

| Colour | Category |
|--------|----------|
| 🔵 Blue | Recyclable |
| 🔴 Red | Non-Recyclable |
| 🟢 Green | Organic |
| ⚪ White | Unknown |

## 🧰 Tech Stack

| Layer | Tools |
|-------|-------|
| Object detection | MediaPipe Tasks, EfficientDet-Lite0 (TFLite, trained on COCO) |
| Backend | Python, Flask, Flask-CORS, OpenCV, Pillow, NumPy |
| Production server | Gunicorn |
| Frontend | [React / Vite — confirm] |
| Hosting | Render (backend), Vercel (frontend) |

## 📁 Project Structure

```
recyclopidia/
├── BACKEND/                  # Flask API
│   ├── app.py                # Detection API and classification logic
│   ├── requirements.txt
│   └── [gunicorn config]     # bind 0.0.0.0:10000, 2 workers, 120s timeout
├── FRONTEND/                 # Web client
├── efficientdet_lite0.tflite # MediaPipe object detection model
└── render.yaml               # Render deployment config for the backend
```

## 🧠 How It Works

1. The frontend sends the image to the backend as a base64 data URL.
2. The backend decodes it and runs MediaPipe's EfficientDet-Lite0 detector.
3. Each detected label (a COCO class such as `banana` or `laptop`) is looked up in predefined sets: `Recyclable`, `Non_Recyclable` and `Organic`. Anything else is `Unknown`.
4. The backend draws coloured bounding boxes on the image and returns both the JSON results and the annotated image.

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- Node.js 18+ (for the frontend)

### 1. Clone the repository

```bash
git clone https://github.com/varundubey2804/recyclopidia.git
cd recyclopidia
```

### 2. Run the backend

```bash
cd BACKEND
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

The API runs at **http://localhost:5002**. On first run, the app downloads the `efficientdet_lite0.tflite` model automatically if it isn't found in the working directory.

### 3. Run the frontend

```bash
cd FRONTEND
npm install
npm run dev
```

Open the URL shown in the terminal (for Vite, usually http://localhost:5173). Make sure the frontend points to your backend URL (`http://localhost:5002` for local development).

> CORS is enabled for `localhost:3000`, `localhost:5173`, `localhost:8080` and the deployed Vercel domains. If you host the frontend elsewhere, add its origin to the `CORS(...)` list in `BACKEND/app.py`.

## 📡 API Reference

### `POST /detect`

Detects objects in an image.

**Request body (JSON)**

```json
{
  "image": "data:image/jpeg;base64,/9j/4AAQSkZJRg..."
}
```

**Response**

```json
{
  "detections": [
    {
      "category": "banana",
      "classification": "Organic",
      "score": 0.87,
      "bbox": { "x": 120, "y": 80, "width": 200, "height": 150 }
    }
  ],
  "annotated_image": "data:image/jpeg;base64,..."
}
```

| Status | Meaning |
|--------|---------|
| 200 | Success (`detections` is empty if nothing was found) |
| 400 | No image provided |
| 500 | Server error while processing the image |

## ☁️ Deployment

### Backend on Render

`render.yaml` defines a Python web service named `recyclopedia-backend`:

- Build: `pip install -r BACKEND/requirements.txt`
- Start: `cd BACKEND && gunicorn app:app`
- Python version: 3.9.0
- Gunicorn: binds to `0.0.0.0:10000`, 2 workers, 120 second timeout

Connect the repository to Render and it will pick up the configuration automatically.

### Frontend on Vercel

Import the `FRONTEND` folder as a Vercel project and set the backend URL in the frontend's environment configuration.

## ⚠️ Limitations

- The model recognises the **80 COCO object classes** only, so many common waste items (food wrappers, cartons, cans) may not be detected.
- Classification is a **fixed lookup by object type**, not by material. For example, whether a bottle is recyclable depends on its material and local rules, which the app cannot see.
- Recycling rules differ by city and country. Treat results as guidance, not a final answer.
- Accuracy drops with blurry images, poor lighting or cluttered scenes.

## 🔮 Future Improvements

- Train or fine-tune a model on waste-specific data (plastic, glass, metal, paper, e-waste)
- Add material-level classification and disposal tips per item
- Support location-specific recycling guidelines
- Real-time detection using the camera stream
- Multi-language support

## 🤝 Contributing

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit and push your changes
4. Open a Pull Request

## 📄 License

This project is licensed under the [MIT] License.

## 👤 Author

**Varun Dubey**
GitHub: [@varundubey2804](https://github.com/varundubey2804)
