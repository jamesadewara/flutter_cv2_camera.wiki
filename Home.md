# Welcome to `flutter_cv2_camera` Wiki!

`flutter_cv2_camera` is a custom Flutter plugin that bridges the power of **OpenCV in C++** with **real-time camera access** in Flutter. It's designed to enable real-time image streaming, frame analysis, and snapshot capturing—perfect for AI/ML projects focused on computer vision.

> 🚀 Currently available on **Linux** with upcoming support for **Web**, **Android**, **Windows**, **macOS**, and **iOS** in weekly updates.

## ✨ Why This Plugin?

As a developer passionate about AI and computer vision, I constantly faced a pain point: **lack of a cross-platform real-time camera plugin that works seamlessly with OpenCV and Flutter**.

Most camera plugins are either platform-limited or lack direct access to frame buffers required for AI/ML models. This plugin aims to solve that by combining the low-level power of C++ OpenCV with the flexibility of Flutter. If you work with mobile or edge AI, this is the plugin you've been waiting for.

## ✅ Key Features

* 🔧 Real-time camera feed powered by C++ OpenCV.
* 🎯 `Cv2Camera` widget to render frames in your Flutter app.
* 🔄 Frame subscription via `onFrame` (NumPy-array format).
* 🖼️ Access raw image bytes via `onByte`.
* 📸 Snapshots with `onSnap` — save or analyze.
* 🔄 Flip camera feed (horizontal/vertical/both) using `flipCode`.
* 🔌 Built with FFI and native C++.
* 💻 **Linux supported** now. Cross-platform rollout coming **weekly**.

## 🚀 Get Started

Ready to integrate `flutter_cv2_camera` into your project?

* [[Installation Guide]]
* [[Basic Usage]]
* [[Examples]]
* [[API Reference]]
* [[Troubleshooting]]
* [[Contributing]]

---

[View on pub.dev](https://pub.dev/packages/flutter_cv2_camera) | [GitHub Repository](https://github.com/yourusername/flutter_cv2_camera) (Replace `yourusername` with your actual GitHub username)