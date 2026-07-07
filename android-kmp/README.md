# Android + Kotlin Multiplatform Roadmap

## Goal
Build production-ready Android apps and reusable Kotlin Multiplatform libraries with shared business logic.

## Topics
- Jetpack Compose UI and custom layouts
- Android architecture patterns: MVVM, Clean Architecture, MVI
- Navigation, lifecycle, ViewModel, SavedState, and process recovery
- Dependency injection with Hilt / Dagger
- Networking and data persistence: Retrofit, Ktor, Room, DataStore
- Offline-first design, WorkManager, background processing
- Android app startup, process death, and state restoration
- Testing: unit tests, instrumentation tests, Compose UI tests
- Shared module architecture and platform target setup
- Common business logic, domain models, and network/data layer
- Platform-specific integration for Android and other targets
- Managing multiplatform dependencies and source sets
- Testing shared code across targets
- Serialization and resource handling in common code
- Interoperability between Kotlin and platform APIs

## Suggested Projects
- Compose app with network + local cache
- Offline-capable app with WorkManager sync
- Shared data and domain module for Android + JVM or Android + iOS
- Sample app that consumes the shared module

## Milestones
- Short term: complete one Android app using Compose, coroutines, and clean architecture
- Medium term: add robust test coverage, offline mode, and polished UI/UX
- Long term: create a KMP shared module and integrate it into an Android app

## Progress Metrics
- Completed projects and GitHub repositories
- Working proof-of-concept Kotlin Multiplatform module
- Documented architecture decisions and issue tracking
- Passing tests and reproducible sample apps
- Self-assessment on interview questions and problem solving

## Blocker Strategy
- Isolate issues with minimal reproducible samples
- Use official docs, source code, and community examples for reference
- Pivot between Android and Kotlin learning when one path stalls
- Keep small, incremental goals to maintain momentum

## Notes
Document how you structure common and platform-specific code, and which abstractions you use to keep the shared layer clean.
