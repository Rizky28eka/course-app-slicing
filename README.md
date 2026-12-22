<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Kursusin: online course app

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Kursusin is an online course interface. The home page greets the learner, shows categories and popular courses in a grid, and a course page lists the lessons, such as an introduction to design thinking.

**Product form:** a mobile app for Android and iOS. It is a UI study with sample courses.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

This project practises a staggered course grid and a lesson list with entrance animations from animate_do.

## Features

**Learning**
- Home with greeting, search and categories.
- Staggered grid of courses.
- Course detail with lesson list and course content.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `^3.8.0`) |
| Interface | flutter_svg, Google Fonts, flutter_staggered_grid_view |
| Animation | animate_do |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.32 or a later 3.x release (Dart SDK `^3.8.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/kursusin.git
cd kursusin
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
