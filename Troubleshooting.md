# Troubleshooting `flutter_cv2_camera`

This page addresses common issues you might encounter while using the `flutter_cv2_camera` plugin. If your problem isn't listed here, please consider opening an issue on the [GitHub repository](https://github.com/amexvilah/flutter_cv2_camera/issues).

## Common Issues and Solutions

### 1. Camera Not Initializing / Permissions Denied (Linux)

**Problem:** Your app crashes or fails to initialize the camera, often with messages related to permissions or camera device access.

**Solution:**
* **Camera Group Membership:** Ensure your user is part of the `video` group, which grants access to camera devices.
    ```bash
    sudo usermod -a -G video $USER
    ```
    After running this, **you must log out and log back in** for the changes to take effect.
* **Camera Device Availability:** Verify that your camera is working correctly outside of Flutter (e.g., using `Cheese` or `VLC`).
* **Multiple Cameras:** If you have multiple cameras, the plugin usually defaults to the first available camera. Future updates might add explicit camera selection.

### 2. OpenCV Library Not Found (Linux)

**Problem:** You get errors during compilation or runtime indicating that OpenCV libraries (`libopencv_core.so`, `libopencv_videoio.so`, etc.) cannot be found.

**Solution:**
* **Install `libopencv-dev`:** Make sure you have the development files for OpenCV installed.
    ```bash
    sudo apt update
    sudo apt install libopencv-dev
    ```
* **CMake Configuration:** Double-check your `linux/CMakeLists.txt` to ensure OpenCV is correctly linked. The plugin's `CMakeLists.txt` should handle this, but if you've made custom modifications, verify that `find_package(OpenCV REQUIRED)` and `target_link_libraries` are correctly configured.

### 3. Build Errors Related to Native Code (Linux)

**Problem:** The Flutter build process fails with errors originating from the `linux/` directory or the `native_cv2/` folder.

**Solution:**
* **Clean Build:** Try cleaning your Flutter project and rebuilding:
    ```bash
    flutter clean
    flutter pub get
    flutter run -d linux
    ```
* **CMake Version:** Ensure your CMake version is 3.10 or higher.
* **Compiler Issues:** Verify your C++ compiler (g++) is correctly installed and configured.

### 4. Performance Issues / Low Frame Rate

**Problem:** The camera feed appears choppy, or frame processing is slow.

**Solution:**
* **Processing Load:** If you're performing heavy computations in your `onFrame` or `onByte` callbacks, optimize your processing logic. Consider offloading heavy tasks to a separate Isolate in Flutter using `compute()` or optimizing your native C++ OpenCV code.
* **Hardware:** Ensure your system meets the minimum requirements for real-time video processing.

### 5. `takeSnap()` Returns Empty Bytes or Fails

**Problem:** The `takeSnap()` method returns an empty `Uint8List` or throws an error.

**Solution:**
* **Camera Initialized:** Ensure the `Cv2CameraController` is fully initialized before calling `takeSnap()`. Wait for `_controller.initialize()` to complete.
* **Camera Stream Active:** Make sure the camera is actively streaming (i.e., the `Cv2Camera` widget is visible and the camera is on).

## Getting More Help

If you've tried the solutions above and are still facing issues, please:

1.  **Check your console/terminal output** for any error messages or warnings.
2.  **Provide detailed information** about your operating system, Flutter version (`flutter doctor -v`), and the exact error messages.
3.  **Open an issue** on the [GitHub repository](https://github.com/amexvilah/flutter_cv2_camera/issues) with all relevant details.

---

[[Back to Home | Home]]