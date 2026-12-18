# Offline AI Try-On — Privacy Policy

**Effective date:** 18 December 2026

**Developer:** Beijing Wanwei Suda Technology Co., Ltd. (“we”, “us”)

**App:** Offline AI Try-On for iPhone

## Summary

Offline AI Try-On is designed to work without an account or a server. Clothing photos, camera frames, pose landmarks, person masks, try-on renders, and garment metadata are processed and stored on your iPhone. We do not operate a backend for the App and do not collect your photos, videos, or camera frames.

## Information processed on your device

- **Photos you select:** A copy is stored in the App’s private storage and processed locally for cropping, background removal, mask refinement, anchor editing, and rendering. The original Photos library is not modified unless you choose to save a try-on photo.
- **Camera frames:** When you open live try-on, AVFoundation provides camera frames to on-device pose and segmentation models and to the Metal renderer. Frames are not written to disk or transmitted. A still image is written to your photo library only when you press the shutter/save button.
- **Derived data:** Background masks, control points, garment types, mesh settings, thumbnails, and saved try-on photos are stored locally in the App’s sandbox or in the photo library you choose.
- **Purchases:** Try-On Pro is a one-time in-app purchase processed by Apple through StoreKit. Apple may process purchase and receipt information under its own privacy policy. We do not receive or store your payment card details. The App checks Apple-provided signed transaction information locally to determine whether Pro is unlocked.

## What we do not do

- We do not create user accounts.
- We do not include advertising, third-party analytics, crash-reporting SDKs, or tracking.
- We do not upload camera frames, face data, body measurements, or garment images to us or to any cloud AI service.
- We do not use the App to train models on your images.
- We do not sell or share personal information.

## Permissions

- **Camera:** used only for live on-device try-on.
- **Photos:** used to choose a garment image and, when you tap save, to add a try-on photo to your photo library.
- **Local storage:** used for your wardrobe and generated assets.

You can revoke permissions in iOS Settings at any time.

## Retention and deletion

Local data remains on your device until you delete an individual garment/import, delete the App, or erase the device. Deleting the App removes its private sandbox data. Photos you explicitly saved remain in your Photos library until you delete them there.

## Network access

The view of your camera and the AI processing do not require a network connection. StoreKit may contact Apple’s servers to load product information, complete a purchase, restore a purchase, or validate a receipt. Those requests are handled by Apple under Apple’s privacy policy.

## Children

The App does not knowingly collect personal information from anyone, including children. There are no accounts, social features, or public uploads.

## Changes

If this policy changes, we will update this page with a new effective date. Material changes will be reflected in the App or its App Store listing.

## Contact

For privacy questions, open an issue at the [Offline AI Try-On support repository](https://github.com/sddzlsc/offline-tryon-docs/issues). Please do not include personal photos or sensitive data in a public issue.
