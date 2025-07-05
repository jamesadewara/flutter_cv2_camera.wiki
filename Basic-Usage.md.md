# Basic Usage of `flutter_cv2_camera`

This page demonstrates the fundamental steps to integrate and use the `flutter_cv2_camera` plugin in your Flutter application.

## 1. Import the Plugin

Start by importing the necessary packages in your Dart file:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_cv2_camera/flutter_cv2_camera.dart';
import 'package:flutter/material.dart';
import 'package:flutter_cv2_camera/flutter_cv2_camera.dart';

class CameraPreviewScreen extends StatefulWidget {
  const CameraPreviewScreen({super.key});

  @override
  State<CameraPreviewScreen> createState() => _CameraPreviewScreenState();
}

class _CameraPreviewScreenState extends State<CameraPreviewScreen> {
  late Cv2CameraController _controller;
  bool _isCameraInitialized = false;

  @override
  void initState() {
    super.initState();
    _initializeCamera();
  }

  Future<void> _initializeCamera() async {
    try {
      _controller = Cv2CameraController(); // Initialize the controller
      await _controller.initialize(); // Initialize the camera device
      setState(() {
        _isCameraInitialized = true;
      });
    } catch (e) {
      print("Error initializing camera: $e");
      // Handle initialization error, e.g., show a user-friendly message
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Failed to initialize camera: $e')),
        );
      }
    }
  }

  @override
  void dispose() {
    _controller.dispose(); // Dispose the camera controller when done
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    if (!_isCameraInitialized) {
      return const Scaffold(
        body: Center(child: CircularProgressIndicator()),
      );
    }

    return Scaffold(
      appBar: AppBar(title: const Text('CV2 Camera Preview')),
      body: Center(
        child: Column(
          children: [
            // The Cv2Camera widget displays the live camera feed
            Cv2Camera(
              controller: _controller,
              width: 640, // Specify desired width for the preview
              height: 480, // Specify desired height for the preview
              // You can also add onFrame and onByte callbacks here
              // onFrame: (frame) {
              //   // Process frame as NumPy array (Uint8List)
              //   print('Frame received: ${frame.bytes.length} bytes');
              // },
              // onByte: (bytes) {
              //   // Access raw image bytes
              //   print('Bytes received: ${bytes.length} bytes');
              // },
              flipCode: 0, // No flip: -1, vertical: 0, horizontal: 1, both: -1
            ),
            Padding(
              padding: const EdgeInsets.all(8.0),
              child: ElevatedButton(
                onPressed: () async {
                  try {
                    final bytes = await _controller.takeSnap();
                    print('Snapshot captured: ${bytes.length} bytes');
                    // You can now save these bytes to a file or process them further
                    if (mounted) {
                      ScaffoldMessenger.of(context).showSnackBar(
                        SnackBar(content: Text('Snapshot captured!')),
                      );
                    }
                  } catch (e) {
                    print("Error taking snapshot: $e");
                    if (mounted) {
                      ScaffoldMessenger.of(context).showSnackBar(
                        SnackBar(content: Text('Failed to take snapshot: $e')),
                      );
                    }
                  }
                },
                child: const Text('Take Snapshot'),
              ),
            ),
          ],
        ),
      ),
    );
  }
}