# W610 AI 안경 검수 체크리스트

*W610 AI Glasses Inspection Checklist* · [한국어](w610-inspection-checklist.md)

Check within about 5 minutes of unboxing that the core hardware works. Before granting any permission to the Chinese companion app (HeyCyan, etc.), use only Android's built-in settings, camera and recorder to spot defects and identify the button KeyCodes.

## 0. Before unboxing (for returns and refunds)

- [ ] Record one continuous video of about 1 minute, starting with the shipping label visible and covering unboxing, power-on and buttons. It serves as evidence in a dispute over a defect on arrival (charging failure, dead camera).

## 1. Exterior · Power · Pairing (1 min)

| Done | Item | How to check |
| :---: | --- | --- |
| ☐ | Lenses and hinges | Look for a twisted frame, scratches on the camera lens and stiff temple arms |
| ☐ | Charging and heat | The LED lights when the cable (magnetic/USB-C) is connected, and the temples do not overheat within 1–2 minutes |
| ☐ | Direct Bluetooth pairing | Without the companion app, W610 (or the device name) appears under Settings → Bluetooth and connects right away for calls and audio |

## 2. Speaker · Microphone (1 min 30 s)

| Done | Item | How to check |
| :---: | --- | --- |
| ☐ | Speaker clarity | Play YouTube or TTS speech and check for distortion at maximum volume and for sound leakage |
| ☐ | Mic pickup and latency | Wearing the glasses, quietly say "내일 아침 7시 알람 맞춰줘" ("Set an alarm for 7 tomorrow morning") into the phone's recorder, then check noise cancellation (ENC) and clipped sentence endings |
| ☐ | Auto-fallback | Turn the glasses off during recording or playback and check that the phone's speaker and mic take over within 1 second |

## 3. Buttons · KeyCodes (1 min 30 s)

| Done | Item | How to check |
| :---: | --- | --- |
| ☐ | Button response | Beep or vibration on single click, double click and long press |
| ☐ | Phone default actions | A long press opens the voice assistant (Google Assistant/Gemini) or triggers the camera shutter |
| ☐ | KeyEvent log | Record once whether the button sends `KEYCODE_HEADSETHOOK`, `KEYCODE_MEDIA_PLAY_PAUSE` or `KEYCODE_VOLUME_UP` |

## 4. Camera · Photo transfer (1 min)

| Done | Item | How to check |
| :---: | --- | --- |
| ☐ | **Close-up sharpness (most important)** | Photograph a receipt or other small print at 30–40 cm and check that the small text is sharp enough for OCR |
| ☐ | Photo transfer method | Check whether photos arrive directly over Bluetooth (BLE) or through a temporary Wi-Fi hotspot (P2P) on the glasses (this decides the app's receiving pipeline) |
