# 💬 Java Android Messenger — Social Chat

![Java](https://img.shields.io/badge/Java-11-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-7.0%2B_(API_24)-3DDC84?style=flat-square&logo=android&logoColor=white)
![Target SDK](https://img.shields.io/badge/targetSdk-35-3DDC84?style=flat-square&logo=android&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-8.11.1-02303A?style=flat-square&logo=gradle&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-REST-4285F4?style=flat-square&logo=google&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

**Java Android Messenger** (app name **Social Chat**) is an **AI chat app for Android** written in plain **Java**. You type a message, the app sends it to **Google's Gemini API** over REST and shows the answer as a chat bubble. The whole conversation is saved on the device in **SQLite**, so it is still there the next time you open the app. No Firebase, no third-party networking library: just `HttpURLConnection`, `org.json` and `SQLiteOpenHelper`, which makes it a small, readable reference project.

<p align="center">
  <img src="./screenshots/chat.jpg" alt="Social Chat conversation" width="280">
</p>

## 📑 Table of Contents

- [Features](#-features)
- [Screenshots](#-screenshots)
- [Screens](#-screens)
- [How to Use](#-how-to-use)
- [Getting Started](#-getting-started)
- [How It Works](#️-how-it-works)
- [Project Structure](#-project-structure)
- [Tech Stack](#-tech-stack)
- [Contributing](#-contributing)
- [License](#-license)
- [Connect with Me](#-connect-with-me)

## ✨ Features

- 🤖 **Gemini replies.** Every message goes to the Gemini `generateContent` endpoint (temperature 0.7, up to 512 output tokens) and the answer appears as a bot bubble.
- 💾 **Saved history.** User and bot messages are stored in a local SQLite database (`chat.db`) and loaded again, oldest first, when the app starts.
- 🗨️ **Chat bubbles.** Your messages are green and right-aligned, bot messages are blue and left-aligned. Each bubble takes 75% of the screen width and has rounded corners with a "tail".
- 🧹 **Clear chat.** The **Clear** button asks for confirmation, then deletes every message.
- 🔁 **Automatic retries.** If the API answers `429 Too Many Requests`, the app waits 2 seconds and tries again, up to 3 attempts.
- ⚠️ **Readable errors.** Network failures, API errors and unexpected responses are shown as a toast instead of crashing the app.
- 🎬 **Small animations.** The input box pops on first focus, the **Send** button bounces, and new bubbles fade and slide in.
- 🧵 **Responsive UI.** API calls run on a background executor, so the screen never freezes while waiting for a reply.

## 📸 Screenshots

| Chat with Gemini | App on the home screen |
| :---: | :---: |
| <img src="./screenshots/chat.jpg" alt="Chat screen" width="240"> | <img src="./screenshots/launcher.jpg" alt="Launcher icon" width="240"> |

**The project in Android Studio** (layout preview of `activity_main.xml`):

![Android Studio](./screenshots/android-studio.jpg)

## 📱 Screens

The app has a single activity, `MainActivity`, built from `res/layout/activity_main.xml`:

| Part | What it shows |
| --- | --- |
| 🏷️ **Header** | Chat icon and the "SocialChat" title in white on a dark gradient background. |
| 💬 **Message area** | A `ScrollView` (`#1E2632`) holding the conversation. It scrolls to the newest message automatically. |
| ⌨️ **Input box** | Rounded text field with the hint "Type your message…", up to 4 lines. |
| 🔴 **Clear button** | Red button. Opens a "Clear Chat" dialog with **Clear** and **Cancel**. |
| 🟢 **Send button** | Green button. Sends the message; an empty message shows "Please enter a message!". |

## 🧭 How to Use

1. Open **Social Chat**.
2. Type a message in the box at the bottom and tap **Send**.
3. Your message appears on the right; a moment later Gemini's answer appears on the left.
4. Close and reopen the app: the conversation is still there.
5. Tap **Clear**, then confirm, to start over with an empty chat.

## 🚀 Getting Started

### 📋 Requirements

| Tool | Version |
| --- | --- |
| Android Studio | **Meerkat Feature Drop (2024.3.2)** or newer (needed for Android Gradle Plugin 8.10) |
| JDK | **17+** (the JetBrains Runtime bundled with Android Studio works) |
| Android SDK | Platform **35** (compileSdk / targetSdk) |
| Device or emulator | **Android 7.0 (API 24)** or newer, with internet access |
| Gemini API key | Free from [Google AI Studio](https://aistudio.google.com/apikey) |

Project settings from Gradle: `applicationId uz.iqbolshoh.socialchat`, `minSdk 24`, `targetSdk 35`, `compileSdk 35`, Java 11 source/target, AGP 8.10.0, Gradle wrapper 8.11.1.

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Iqbolshoh/java-android-messenger.git
cd java-android-messenger
```

### 2️⃣ Open it in Android Studio

**File → Open**, pick the `java-android-messenger` folder and wait for the Gradle sync to finish. Android Studio writes your SDK path to `local.properties`; that file is git-ignored.

### 3️⃣ Configure the backend (Gemini API)

The only backend is the Gemini REST API. Open `app/src/main/java/uz/iqbolshoh/socialchat/ApiService.java` and put your key in place of the placeholder:

```java
private static final String API_KEY = "API_KEY";
```

The model is part of `GEMINI_URL` in the same file (`gemini-1.5-flash` in the code). Google retires older models over time, so if requests fail with `404`, switch it to a current model from the [Gemini models list](https://ai.google.dev/gemini-api/docs/models), for example `gemini-2.5-flash`.

> 🔐 **Never commit a real API key.** Keep the placeholder in git and use your key only locally. For a production app, move the key to `local.properties` + `BuildConfig`, or better, call Gemini through your own server.

### 4️⃣ Build and run

- In Android Studio: select an emulator or a connected device and press **Run ▶**.
- From the command line:

```bash
./gradlew assembleDebug          # builds app/build/outputs/apk/debug/app-debug.apk
./gradlew installDebug           # installs it on the connected device/emulator
./gradlew test                   # runs the unit tests
```

On Windows use `gradlew.bat` instead of `./gradlew`.

## ⚙️ How It Works

1. 📤 **Send:** `MainActivity` saves your message to SQLite, redraws the list and hands the text to a single-thread `Executor`.
2. 🌐 **Request:** `ApiService.getGeminiResponse()` posts `{"contents":[{"parts":[{"text": …}]}], "generationConfig": {…}}` to Gemini with a 10 s connect / 30 s read timeout, and retries on HTTP 429.
3. 🧩 **Parse:** the first candidate's first text part is returned as `{"text": "…"}`; any problem becomes `{"error": "…"}`.
4. 📥 **Show:** back on the UI thread, the reply is saved as a bot message and the list is redrawn, or the error is shown as a toast.

The `messages` table has four columns: `id` (autoincrement), `content`, `isUser` (1 = you, 0 = bot) and `timestamp` (milliseconds).

## 🗂 Project Structure

```
java-android-messenger/
├── app/
│   ├── build.gradle                           # App module: SDK levels, dependencies
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml            # INTERNET permission, launcher activity
│       │   ├── java/uz/iqbolshoh/socialchat/
│       │   │   ├── MainActivity.java          # Chat screen: input, bubbles, animations, clear dialog
│       │   │   ├── ApiService.java            # Gemini REST call, retries, JSON parsing
│       │   │   ├── Message.java               # Message model (id, content, isUser, timestamp)
│       │   │   └── MessageDatabaseHelper.java # SQLite schema and add / list / clear
│       │   └── res/
│       │       ├── layout/activity_main.xml   # Header, message area, input and buttons
│       │       ├── drawable/                  # Gradient background, input and button shapes, chat icon
│       │       ├── values/                    # App name, colours, theme
│       │       └── mipmap-*/                  # Launcher icons
│       ├── test/                              # Unit test
│       └── androidTest/                       # Instrumented test
├── gradle/libs.versions.toml                  # Version catalog (AGP, AndroidX, Material)
├── build.gradle · settings.gradle             # Root Gradle config
├── screenshots/                               # Images used in this README
└── LICENSE
```

## 🛠 Tech Stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Material Design](https://img.shields.io/badge/Material_Design-757575?style=for-the-badge&logo=materialdesign&logoColor=white)

## 🤝 Contributing

Contributions are welcome! Some ideas:

- 🔑 read the API key from `local.properties` through `BuildConfig` instead of a source constant;
- 🧠 send the previous messages as context, so Gemini remembers the conversation;
- 📜 switch the message list to a `RecyclerView` and only append new bubbles;
- ⌛ a "typing…" indicator while waiting for the reply;
- 📋 copy / share a message with a long press;
- 📝 Markdown rendering for bot answers;
- 🌗 a dark/light theme toggle.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-idea`.
3. Commit your changes: `git commit -m "Add my idea"`.
4. Push the branch and open a pull request.

## 📄 License

This project is open-source and available under the [MIT License](./LICENSE).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
