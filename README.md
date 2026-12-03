<p align="center">
  <img src="docs/media/miko-cover.png" width="100%" alt="Miko Learn Turkish — a native iOS portfolio project for Turkish lessons from A1 to A2">
</p>

<p align="center">
  Short, interactive Turkish lessons for Russian-speaking learners.
</p>

<p align="center">
  <strong>28 lessons</strong> &nbsp;·&nbsp; <strong>217 exercises</strong> &nbsp;·&nbsp; <strong>9 exercise types</strong>
</p>

<p align="center">
  <a href="#app-preview">App preview</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#run-in-xcode">Run in Xcode</a> &nbsp;·&nbsp;
  <a href="docs/README.ru.md">Русская версия</a>
</p>

## App preview

<p align="center">
  <img src="docs/media/miko-gallery.png" width="100%" alt="Three Miko screens: the daily goal and next lesson, the A1 and A2 course map, and a greeting exercise with correct-answer feedback">
</p>

<p align="center">
  <a href="docs/media/home.png">Home screen</a> &nbsp;·&nbsp;
  <a href="docs/media/course.png">Course map</a> &nbsp;·&nbsp;
  <a href="docs/media/lesson.png">First lesson</a><br>
  <sub>Full-size screenshots from an iPhone 16 Pro simulator</sub>
</p>

## How learners use Miko

1. **Start a lesson.** A1 introduces greetings and everyday vocabulary. A2 adds topics such as weather, shopping and travel.
2. **Practice in different ways.** Translate phrases, match words, build sentences and listen to Turkish prompts. Pronunciation exercises use Apple Speech where available. Written answers distinguish `i` from `ı`.
3. **Come back to review.** Completed lessons stay available in practice mode. XP, daily goals and streaks track progress. Weekly leagues are available with a configured backend.

## Architecture

| Area | Implementation |
| --- | --- |
| **Interface** | Native SwiftUI screens, reusable design components and Russian and English interface strings. The course itself teaches Turkish from Russian. |
| **Local progress** | SwiftData stores completions and progress. Course content ships in the app, and a guest can start without an account. |
| **Cloud sync** | Supabase Auth and PostgreSQL keep signed-in progress separate from the guest profile. Row Level Security scopes progress to its owner. Restoring completed lessons does not award XP again. |

### Beta verification

The published beta snapshot passed **368 unit tests** and built in **Debug** and **Release** for iOS Simulator. Swift Testing and XCTest cover answer validation, progress restoration and the main UI flows. Audio and speech still need verification on a physical iPhone.

## Run in Xcode

1. Open [Miko.xcodeproj](Miko.xcodeproj) in Xcode 16.4 or later.
2. Select the **Miko** scheme and an iPhone simulator with iOS 18 or later.
3. Press **Run** and complete onboarding. The guest course is available without backend configuration.

To try authentication, cloud sync or weekly leagues, create a Supabase project and follow the [backend setup guide](SUPABASE_SETUP.md). For a physical device, choose your own Apple development team in **Signing & Capabilities**.

---

Portfolio project by [Uladzislau Pryma](https://github.com/KEKOmg). The bundled [Lexend typeface](https://github.com/googlefonts/lexend) uses the [SIL Open Font License 1.1](Miko/Resources/Fonts/OFL-Lexend.txt).
