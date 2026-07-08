# Your AI Plant — by Galaxy Master

A virtual pet plant with a real AI mind.

## Structure
```
www/index.html          ← the game (only file that changes between updates)
assets/icon.png         ← 1024px app icon source (full-bleed)
assets/icon-foreground.png / icon-background.png  ← adaptive-icon layers
capacitor.config.json · package.json · codemagic.yaml
```

## Build (GitHub + Codemagic)
1. Push this repo to a NEW GitHub repository.
2. codemagic.io → log in with GitHub → add this repo.
3. It auto-detects codemagic.yaml → Start build (workflow: android-debug-apk).
4. The build generates the app icons from assets/, then builds the APK.
5. APK arrives in Artifacts + emailed to you (~10 min).

## Updating the game later
Replace www/index.html with the new build, commit, push. Rebuild. Icons persist.

## Microphone (optional)
After the first `cap add android`, add to android/app/src/main/AndroidManifest.xml
(above <application>):
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
Then commit the android/ folder. Chat/AI works without this; only mic needs RECORD_AUDIO.

## AI backend
Deploy plant-chat-worker.js (v4.1) to Cloudflare with the USAGE KV namespace bound.
