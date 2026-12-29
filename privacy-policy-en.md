<!--
Published at (GitHub Pages from the "docs/" directory):
https://coderqinrui.github.io/moodmanager/privacy-policy-en.html
-->

# "Mood Manager" Privacy Policy

Language / 语言：[English](privacy-policy-en.html) | [简体中文](privacy-policy.html)

Effective date: December 29, 2026
Operator: Ruiguang Qin
Contact email: 1352045657@qq.com

"Mood Manager" (the "App") is a local app that helps you record your mood, write diary entries, observe mood trends, and practice breathing relaxation. We take your privacy very seriously. This policy explains how the App handles your information.

## 1. Information We Collect

**The App does not collect, upload, share, or sell any of your personal information.** The App has no account system, no self-hosted servers, no third-party SDKs, advertising, or analytics tools, and does not track you across apps or websites.

The following content you create while using the App is stored only locally on your device:

- Mood records: mood type, intensity, and time of recording;
- Diary content: text, text transcribed from your voice, photos you choose to add, stickers, tags, and optional place names and coordinates;
- Breathing exercise records: exercise type, duration, and completion time;
- App settings: reminder preferences, app lock switch, and similar settings.

## 2. How We Protect Your Information

- Local data is encrypted with AES-GCM before being stored in the App's local database; the encryption key is stored in the system keychain;
- The database and media files are protected by iOS file protection;
- When "App Lock" is enabled, opening or returning to the App requires Face ID or your device passcode;
- When the App goes to the background, its content is covered by a privacy overlay.

## 3. Permissions and System Services

The App requests permissions only when you actively use the relevant feature, and never asks for unrelated permissions at launch:

| Permission / System Service | When It Is Used | Details |
|---|---|---|
| Microphone, Speech Recognition | To transcribe your voice into diary text | Processed by the system Speech framework; on-device recognition is preferred when available, otherwise processing may be handled by Apple services; the developer never receives your audio or text |
| Location | When you actively add a place to a diary entry | Used to display and record the place name; reverse geocoding is handled by system location and map services (Apple); you may deny access or enter a place manually |
| Face ID / Device Passcode | To unlock App Lock | Biometric authentication is handled by the device's Secure Enclave; the App cannot read your biometric data |
| Notifications | For local reminders you enable | Local notifications; no server is involved |
| Photos | When you actively choose images for a diary entry | Only accesses the images you actively select |

## 4. Data Storage, Backup, and Deletion

- Your data is stored in the App's sandbox on this device. If you enable iCloud Backup or use a computer backup, your data may be included in your device backup, which is controlled by your own and Apple's backup settings.
- You can delete all local data at any time in the App under "Settings → Clear All Data" (including records, media files, and breathing records), which also rotates the local encryption key.
- Uninstalling the App deletes the local data in the App's sandbox. Due to system keychain behavior, the encryption key item may remain in the device keychain after uninstalling, but there is no encrypted data left that it can decrypt; you may clear it in system settings or overwrite it by reinstalling the App.

## 5. Protection of Minors

If you are under 14 years of age (or the age required by the laws of your region), please use the App with the consent and guidance of a guardian.

## 6. Health Disclaimer

The App is intended only for mood recording, self-awareness, and relaxation exercises. It does not provide medical diagnosis, treatment advice, or psychotherapy services, and is not a substitute for professional psychological counseling or medical help. If you are experiencing persistent emotional distress or a mental health crisis, please seek professional help promptly or call a local mental health hotline.

## 7. Policy Updates

If this policy changes, we will publish the updated version on this page and update the effective date.

## 8. Contact Us

If you have any questions about this policy or your privacy, please contact us:

- Email: 1352045657@qq.com
