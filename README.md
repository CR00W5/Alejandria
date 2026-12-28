# Alejandría — Digital Reading & Library App

![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B-3DDC84?style=flat&logo=android&logoColor=white)
![Status](https://img.shields.io/badge/Status-Released-2EA44F?style=flat)
![Formats](https://img.shields.io/badge/Formats-EPUB%20%7C%20PDF%20%7C%20CBR%20%7C%20CBZ-8A2BE2?style=flat)
![Themes](https://img.shields.io/badge/Themes-Customizable-FF69B4?style=flat)

**A personal digital library and reading app inspired by the Windows Phone and Nokia Lumia aesthetic.**

Alejandría brings together a comfortable reading experience for books, comics, and manga with a customizable library where you can organize your collection, write reviews, and make the interface feel like your own. Available in English and Spanish.

---

## Table of Contents

- [Features](#features)
- [Design & Customization](#design--customization)
- [What's New](#whats-new)
- [Building from Source](#building-from-source)
- [About the Project](#about-the-project)

---

## Features

### Reading

| Feature | Description |
| :--- | :--- |
| EPUB & PDF Reader | Read your books within the app. |
| Comics & Manga | Open CBR and CBZ files, or read any PDF as a comic or manga. |
| Narrator | Listen to EPUBs and PDFs (book view) in English (US, UK) or Spanish (Latin America, Spain). |
| Bookmarks | Mark pages and find them on the progress bar, in the page overview, and under "More". |
| Highlights & Notes | Highlight passages and add your own comments. |
| Page Overview | Tap "page X of Y" to see every page at once. |
| Text Search | Find words and phrases within your books. |
| Full Screen | Read without distractions, with a progress bar or arrows that you can hide. |

### Library

| Feature | Description |
| :--- | :--- |
| Visual Library | Browse your books through their covers. |
| Series | Group a saga's books, comics, or manga and read them one after another. |
| Collections & Favorites | Organize your books your way. |
| Reading Now & Read Before | Jump back into your latest reads. |
| Book Details | Edit title, author, cover, and synopsis, or search for them online. |
| Ratings & Reviews | Rate your books and write your own reviews. |
| Hidden Books | Keep books private behind a password. |
| Backup & Restore | Save your whole library to a .zip file. |
| Management | Delete books or collections, reset reading progress, or clear the library. |

---

## Design & Customization

Alejandría takes inspiration from the visual identity of Windows Phone, particularly its use of typography, accent colors, content blocks, and transitions between sections.

- **Themes:** Dark (default), Light, AMOLED, and System.
- **Accent colors:** Crimson by default, plus 20 presets and a custom color picker.
- **Backgrounds:** The default background, your last book's cover, or your own photo.
- **Layout:** Portrait and landscape, on phones and tablets, with adjustable interface size.
- **Performance mode:** For older or slower devices.

The goal is to give your library a distinct personality without compromising the reading experience.

---

## What's New

See the [changelog](CHANGELOG.md) for everything that was added, renewed, and fixed.

---

## Building from Source

Built with Kotlin, Jetpack Compose, and Readium.

1. Download the project and open the `Alejandria` folder in Android Studio (*File > Open*).
2. Wait for Gradle to sync (internet required).
3. Connect your phone with USB debugging enabled and press *Run*.

For smoother performance, switch the build variant of `app` from `debug` to `release` in *View > Tool Windows > Build Variants*. Update over the existing app instead of uninstalling it, so you keep your library and notes.

---

## About the Project

Alejandría was born out of my love for reading and the Windows Phone aesthetic. I've put a lot of time and effort into bringing it to life, and honestly, it's pretty lovely to see one of my ideas finally make it beyond the pages of my notebooks.

After seeing how warmly the project was received, I kept working on it, and it has now grown from an early version into a fully usable reading app.

I hope you enjoy using it as much as I've enjoyed making it! :)
