# 4. Implementierte Funktionen
## A) Kamera- und Modellinitialisierung
Kamera-Zugriff: expo-camera initialisiert die Kamera und fragt beim Benutzer um Erlaubnis.
Model-Load: @tensorflow/tfjs-core wird bereitgestellt, und das MoveNet-Modell wird mit poseDetection.createDetector geladen.
## B) Echtzeit-Frame-Handling und Pose-Analyse
Die onCameraFrame-Funktion wird alle 1000 ms (1 Sekunde) aufgerufen. Jedes Frame wird in ein ImageBitmap konvertiert und zur Schätzung der Pose verwendet:

Kamera-Frame-Konvertierung: Konvertiert das Bild in ein TensorFlow-taugliches Format.
Pose-Analyse: Die estimatePoses-Methode gibt Keypoints der Pose zurück, die in der Konsole angezeigt werden.
## C) Keypoint-Rendering in WebGL
Die GLView-Komponente von Expo wird verwendet, um die Keypoints in WebGL anzuzeigen.
Rendering-Funktion: Die Funktion drawKeypoint platziert die Keypoints auf dem Canvas.
Position und Skala: Keypoints werden an die Bildschirmeigenschaften angepasst und die Zeichenfunktion rendert jeden Punkt einzeln auf dem Canvas.