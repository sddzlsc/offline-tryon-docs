# Offline AI Try-On — Support

**Developer:** Beijing Wanwei Suda Technology Co., Ltd.

## Contact

Open an issue on the [GitHub support page](https://github.com/sddzlsc/offline-tryon-docs/issues). Please describe your iPhone model, iOS version, app version, and what happened. Do not attach personal photos, faces, or other sensitive information to a public issue.

## Quick start

1. Choose **Import a garment** and pick a product image from Photos. PNG, JPEG, and HEIC are supported.
2. Crop and frame the whole garment. Start with a flat-lay or white-background product photo.
3. Review the cutout. Switch between Automatic, White backdrop, and Complex photo. **Complex photo is an experimental Apple Vision foreground extractor.**
4. If edges need work, paint **Keep** or **Erase**, use **Undo**, zoom with **Move** mode, and use **Feather** to soften the mask.
5. Check the auto-selected garment type (Top, Pants, or Skirt), drag fit anchors, add or delete custom points, choose the mesh density, preview the deformation, and save to your local wardrobe.
6. Open **Start virtual try-on**, tap garments in the Outfit tray to wear them, and move your body. A top plus trousers/skirt can be combined with Try-On Pro.
7. On a live camera, tap the shutter to save a try-on photo to Photos.

## Free and Pro

The free core includes on-device try-on with one garment at a time, three imported garment slots, the three built-in sample garments, all cutout tools (including the experimental complex-background extractor), manual mask and anchor editing, and saving try-on photos.

**Try-On Pro** is a one-time purchase (not a subscription) that unlocks unlimited imported garment slots and multi-garment outfit layers (for example, a top with trousers or a skirt). Use **Restore Purchases** in the Pro screen or Settings if you reinstall the app. Payment, refunds, and purchase history are handled by Apple.

## Why can't the simulator use the camera?

The iOS Simulator has no camera. Live camera capture and real-device FPS/thermal testing require a physical iPhone (target: iPhone 15 Pro and newer). On Simulator the app offers an explicitly labelled synthetic demo preview; it is not live camera data and its metrics are not device performance claims.

## Known limits in version 1

- Best results come from white-background or flat-lay product photos. Complex model shots are experimental.
- Automatic anchors are estimates. Drag them to refine the fit.
- Occlusion in version 1 uses pose-guided capsules plus an Apple Vision whole-person mask. SCHP/human-part parsing is not included, so extreme poses, loose sleeves crossing the torso, and complex layered outfits can still show artifacts.
- All AI models and rendering run locally. StoreKit is the only system feature that contacts Apple when purchasing or restoring.

## Troubleshooting

- **“Camera access is off”** — allow Camera in iOS Settings for Offline AI Try-On.
- **“No garment was found”** — recrop closer to the garment, try White backdrop, or choose Complex photo on a real device.
- **Vision says it is unavailable** — the extractor may not have found a clear subject or the current runtime lacks the Vision inference context (common on Simulator). Try another method or a physical iPhone.
- **Pro doesn't appear** — check your connection to the App Store, tap Restore Purchases, and make sure you are using the same Apple Account that purchased Pro.

## Legal

- [Privacy Policy](privacy.html)
- [Terms of Use](terms.html)
- Apple’s Standard End User License Agreement: <https://www.apple.com/legal/internet-services/itunes/dev/stdeula/>
