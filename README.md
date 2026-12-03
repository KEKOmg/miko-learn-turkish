<p align="center">
  <img src="Miko/Resources/Assets.xcassets/Mascot.imageset/Mascot.png" width="160" alt="Miko, a blue parrot wearing a red fez">
</p>

<h1 align="center">Miko Learn Turkish</h1>

<p align="center">
  <strong>A Turkish course from A1 to A2, built for iPhone.</strong><br>
  Short lessons for Russian-speaking learners, with listening, pronunciation and practice.
</p>

<p align="center">
  <strong>iOS 18+</strong> · Swift 6 · SwiftUI · SwiftData · Supabase
</p>

<p align="center">
  <a href="#screenshots">Screenshots</a> ·
  <a href="#how-its-built">How it’s built</a> ·
  <a href="#run-in-xcode">Run in Xcode</a> ·
  <a href="docs/README.ru.md">По-русски</a>
</p>

## Screenshots

<p align="center">
  <a href="docs/media/home.png"><img src="docs/media/home.png" width="235" alt="Miko home screen with the next lesson, daily goal and hearts"></a>
  <a href="docs/media/course.png"><img src="docs/media/course.png" width="235" alt="Miko course map with A1 and A2 levels and lesson progress"></a>
  <a href="docs/media/lesson.png"><img src="docs/media/lesson.png" width="235" alt="Miko lesson asking the learner to translate Merhaba"></a>
</p>

<p align="center"><sub>Home · Course map · First lesson. Captured on an iPhone 16 Pro simulator.</sub></p>

## The course

**28 lessons · 217 exercises · 9 exercise types.** A1 starts with greetings and everyday vocabulary. A2 moves into topics such as weather, shopping and travel. Completed lessons can be replayed in practice mode.

The app includes translations, matching, sentence building, listening and pronunciation. It uses system text-to-speech for Turkish audio and Apple Speech for supported pronunciation exercises. Written answers distinguish dotted and dotless Turkish letters, such as `i` and `ı`.

Learners can follow their progress through XP, daily goals, streaks and hearts. Weekly leagues are available with a configured backend.

## How it’s built

| Area | Implementation |
| --- | --- |
| **Interface** | Native SwiftUI screens, reusable design components and Russian and English interface strings. The course itself teaches Turkish from Russian. |
| **Local progress** | SwiftData stores completions and progress. Course content ships in the app, and a guest can start without an account. |
| **Cloud sync** | Supabase Auth and PostgreSQL keep signed-in progress separate from the guest profile. Row Level Security scopes progress to its owner. Restoring completed lessons does not award XP again. |
| **Testing** | Swift Testing and XCTest cover answer validation, progress restoration and main UI flows. The published beta snapshot passed **368 unit tests** and built in **Debug** and **Release** for iOS Simulator. |

## Run in Xcode

1. Open [Miko.xcodeproj](Miko.xcodeproj) in Xcode 16.4 or later.
2. Select the **Miko** scheme and an iPhone simulator with iOS 18 or later.
3. Press **Run** and complete onboarding. The guest course is available without backend configuration.

To try authentication, cloud sync or weekly leagues, create a Supabase project and follow the [backend setup guide](SUPABASE_SETUP.md). For a physical device, choose your own Apple development team in **Signing & Capabilities**.

This is a portfolio beta. Audio and speech behavior on physical hardware still need verification.

---

Portfolio project by [Uladzislau Pryma](https://github.com/KEKOmg). The bundled [Lexend typeface](https://github.com/googlefonts/lexend) uses the [SIL Open Font License 1.1](Miko/Resources/Fonts/OFL-Lexend.txt).
