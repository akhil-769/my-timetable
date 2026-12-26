# My Timetable 📅

A **simple, offline class timetable app for students** — with a reminder notification **5 minutes before every class** so you never walk in late.

No account, no sign-up, no internet needed. Your schedule lives on your phone.

---

## 📸 Screenshots

| Today (Monday) | Wednesday | Thursday (with labs) | Friday |
|:--:|:--:|:--:|:--:|
| ![Today view](screenshots/01-today-monday.jpg) | ![Wednesday](screenshots/03-wednesday.jpg) | ![Thursday labs](screenshots/05-thursday-labs.jpg) | ![Friday](screenshots/07-friday.jpg) |

*More screenshots (every day of the week) are in the [`screenshots/`](screenshots/) folder.*

---

## ✨ Features

- **Your weekly timetable** — add each class with its **subject**, **teacher**, **room**, **course code**, **day**, and **time**.
- **Day-by-day view** — swipe between **Mon–Sat** tabs; the current day is marked with a dot and labelled **"Today"**, and each day shows its **class count** (e.g. *5 classes*).
- **Clean timeline layout** — classes sit on a vertical timeline with hour markers, each card carrying a **colour-coded accent** so subjects are easy to tell apart at a glance.
- **Lab tagging** — practical sessions get a **`LAB` badge** so they stand out from lectures.
- **Live clock & next-class highlight** — the app ticks in real time and shows which class is **coming up next**.
- **Reminders 5 minutes before each class** — a notification goes off 5 minutes before every class so you have time to get there. Toggle it on/off in **Settings**.
- **Add / edit / delete classes** — full control over your schedule, changes saved instantly on-device.
- **Survives reboots & updates** — reminders are automatically re-scheduled after you restart your phone or update the app.
- **Test reminder button** — instantly fires a sample reminder for your next class so you can check it works.
- **Theme / accent colour** — a clean look with a colour accent you can set.
- **Fully offline** — everything is stored locally. No data leaves your device.

## 🔔 How the reminders work

1. For each class in your timetable, the app schedules an **exact alarm** for **5 minutes before** the class start time.
2. When it fires, you get a notification on the **"Class reminders"** channel telling you what's next.
3. After a reboot or app update, the alarms are rebuilt automatically — so you don't have to re-open the app.

> On newer Android versions you'll be asked to allow **Notifications** and **Alarms & reminders** for on-time delivery. The app links you straight to the setting.

## 📲 Install

1. Download [`app-release/my-timetable.apk`](app-release/my-timetable.apk).
2. On your Android phone, open the file and allow **"Install unknown apps"** for your browser/file manager if prompted.
3. Open **My Timetable**, allow notifications + alarms, and start adding your classes.

*(APK is an unsigned/self-signed debug-style release — fine for personal/sideload use.)*

## 🛠️ Tech

- **Platform:** Android (native)
- **Language:** Kotlin
- **Build:** Android Gradle Plugin 8.5.2
- **Package:** `com.mytimetable.app`
- **Min / target Android:** see the app manifest
- **Key components:** `MainActivity`, `SettingsActivity`, `Scheduler` (exact alarms), `AlarmReceiver`, `BootReceiver`, local `Store` (SharedPreferences)
- **Permissions used:** `POST_NOTIFICATIONS`, `SCHEDULE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED`

> ℹ️ This repository currently ships the **built APK and documentation**. If you have the Kotlin/Gradle source, drop it in and update this section — add a `./gradlew assembleRelease` build step.

## 🚀 Roadmap — nice things to add

Ideas to make it even more useful for students:

- [ ] **Configurable reminder time** — let students pick 5 / 10 / 15 minutes (or two reminders: one early, one at start).
- [ ] **Colour-coded subjects** — each subject gets its own colour on the grid.
- [ ] **Teacher & notes per class** — room is there; add teacher name and a notes/homework field.
- [ ] **Week A / Week B** support — for schools with fortnightly rotations.
- [ ] **Free-period / break** markers and a "no classes today" friendly message.
- [ ] **Home-screen widget** showing the next class at a glance.
- [ ] **Import / export** the timetable (JSON or share link) to back up or move phones.
- [ ] **Timetable image import** — snap a photo of the printed timetable and fill it in.
- [ ] **Silent/Do-Not-Disturb during class** automation.
- [ ] **Exam / assignment countdowns** alongside classes.
- [ ] **Dark mode** following the system theme.
- [ ] **Multiple timetables** (e.g. normal week vs exam week).

## 📄 License

No license yet — add one (MIT is a good, permissive default for a student project) if you want others to reuse it.

---

*Built as a lightweight timetable + reminder app for students.*
