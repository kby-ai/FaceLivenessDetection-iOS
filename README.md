<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# Face Liveness Detection SDK for iOS

This repository demonstrates real-time face liveness detection (face anti-spoofing) on iOS using the KBY-AI Basic Face SDK. It helps mobile apps verify that a real person is in front of the camera, protecting eKYC, digital onboarding, and biometric authentication from spoofing.

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/u/kbyai)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

### Face SDK (Mobile) Repositories

  | No.      | Repository | SDK Details |
  |------------------|------------------|------------------|
  | 1        | [Face Liveness Detection - Android](https://github.com/kby-ai/FaceLivenessDetection-Android)    | Basic SDK |
  | ➡️        | <b>[Face Liveness Detection - iOS](https://github.com/kby-ai/FaceLivenessDetection-iOS)</b>    | <b>Basic SDK</b> |
  | 3        | [Face Recognition + Face Liveness Detection - Android](https://github.com/kby-ai/FaceRecognition-Android)    | Standard SDK |
  | 4        | [Face Recognition + Face Liveness Detection - iOS](https://github.com/kby-ai/FaceRecognition-iOS)    | Standard SDK |
  | 5        | [Face Recognition + Face Liveness Detection - Flutter](https://github.com/kby-ai/FaceRecognition-Flutter)        | Standard SDK |
  | 6        | [Face Recognition + Face Liveness Detection - Ionic Cordova](https://github.com/kby-ai/FaceRecognition-Ionic-Cordova)        | Standard SDK |
  | 7        | [Face Recognition + Face Liveness Detection - React Native](https://github.com/kby-ai/FaceRecognition-React-Native)        | Standard SDK |
  | 8        | [Face Attribute - Android](https://github.com/kby-ai/FaceAttribute-Android)        | Premium SDK |
  | 9        | [Face Attribute - iOS](https://github.com/kby-ai/FaceAttribute-iOS)        | Premium SDK |
  | 10        | [Face Attribute - Flutter](https://github.com/kby-ai/FaceAttribute-Flutter)        | Premium SDK |

> Looking for the server version? See the [KBY-AI product catalog](https://github.com/kby-ai/Product).

## Download on the App Store

<a href="https://apps.apple.com/us/app/face-liveness-detection/id6448392118" target="_blank">
  <img alt="Download on the App Store" src="https://user-images.githubusercontent.com/125717930/235276083-d20fe057-214d-497c-a431-4569bbeed2fe.png" height=80/>
</a>

## Performance Video

Watch the [demo video on YouTube](https://www.youtube.com/watch?v=qOAlsq6uba0) to see it in action.

[![iOS face liveness detection demo video](https://img.youtube.com/vi/qOAlsq6uba0/0.jpg)](https://www.youtube.com/watch?v=qOAlsq6uba0)

## Screenshots

<p float="left">
  <img alt="iOS face liveness detection screenshot 1" src="https://user-images.githubusercontent.com/125717930/231923322-d675622c-972c-4a10-9a7a-e94607dbf5bb.png" width=300/>
  <img alt="iOS face liveness detection screenshot 2" src="https://github.com/kby-ai/FaceLivenessDetection-iOS/assets/125717930/1c28d837-67be-4e6a-b408-01ae8d847fd0" width=300/>
</p>

<p float="left">
  <img alt="iOS face liveness detection screenshot 3" src="https://user-images.githubusercontent.com/125717930/231923346-9ff7015a-9c68-4984-b7b0-0beb7f7387f4.png" width=300/>
  <img alt="iOS face liveness detection screenshot 4" src="https://user-images.githubusercontent.com/125717930/231923352-f9403d52-69e5-4f5d-b5ee-0e48ede8ec6f.png" width=300/>
</p>

## SDK License

This SDK requires a license for each bundle ID.

This code shows how to activate the SDK with your license key:

https://github.com/kby-ai/FaceLivenessDetection-iOS/blob/ff6722b7946797f0c9f2314f88eb43a96ac59f57/FaceLivenessDetection/ViewController.swift#L18-L27

To request a license, contact the KBY-AI team:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## About SDK

### Setup

1. Copy the SDK (`facesdk.framework` folder) to the root folder of your project.

2. Add the SDK framework to your project in Xcode.

> Project Navigator > General > Frameworks, Libraries, and Embedded Content

![iOS face liveness detection example](https://user-images.githubusercontent.com/125717930/231925359-ef30b3c0-d2d9-4b32-ae57-80b42b021b91.png)

3. Add the bridging header to your project settings.

> Project Navigator > Build Settings > Swift Compiler - General

![iOS face liveness detection example](https://user-images.githubusercontent.com/125717930/231926873-6a510b63-209a-480f-8486-ec11b1962613.png)

### Initializing the SDK

**Step 1**

Activate the SDK with the license key you received.
```swift
FaceSDK.setActivation("...") 
```

Returns `SDK_SUCCESS` if activation succeeds, or an error code otherwise.

**Step 2**

After activation, initialize the SDK.
```swift
FaceSDK.initSDK()
```
Returns `SDK_SUCCESS` if initialization succeeds, or an error code otherwise.

### Face Detection and Liveness Detection

A single function performs both face detection and face liveness detection:
```swift
let faceBoxes = FaceSDK.faceDetection(image)
```

https://github.com/kby-ai/FaceLivenessDetection-iOS/blob/ff6722b7946797f0c9f2314f88eb43a96ac59f57/FaceLivenessDetection/CameraViewController.swift#L62-L78

The function takes a `UIImage` and returns a list of `FaceBox` objects, each containing the face rectangle, liveness score, and face angles (`yaw`, `roll`, and `pitch`).
