# FocusBoard Development Roadmap

## 🚀 Project Overview
Cross-platform (iOS + macOS Catalyst) productivity app built with SwiftUI, SwiftData, and modern iOS development practices. This serves as a portfolio-ready application demonstrating breadth and depth across iOS development concepts.

## 📋 Development Milestones

### M1 – Project & Repo Setup (Day 0-1)
**Status:** ✅ COMPLETED
- [x] Create private GitHub repo "FocusBoard" with standard _main_ & _develop_ branches
- [x] Configure Xcode project with iOS + Mac Catalyst targets and SwiftData enabled
- [ ] Add SwiftLint / GitHub Actions CI skeleton

**Completion Criteria:** Clean build on both targets and first CI pass

---

### M2 – SwiftData Models & Persistence (Day 1-2)
**Status:** 🔄 IN PROGRESS
- [ ] Define Item, Tag, and Preference models with @Model
- [ ] Implement basic CRUD helpers and preview sample data
- [ ] Unit-test create / fetch / delete flows

**Completion Criteria:** CRUD tests pass and sample data renders in Preview

---

### M3 – Networking + Offline Cache (Day 2-4)
**Status:** ⏳ PENDING
- [ ] Build APIClient with async/await and generic decoders
- [ ] Cache fetched JSON to disk via FileManager
- [ ] Add "isStale" logic & background refresh
- [ ] Write retry wrapper with exponential back-off

**Completion Criteria:** Toggle Wi-Fi → data still shows; log demonstrates cache then refresh

---

### M4 – Explore Tab UI (Day 4-6)
**Status:** ⏳ PENDING
- [ ] TabView with Explore list using SwiftUI LazyVStack
- [ ] Pull-to-refresh + ProgressView overlay
- [ ] NavigationLink to DetailView
- [ ] Sorting & search bar bound to @Environment(\.sortOption)

**Completion Criteria:** Smooth scrolling list populated from API / cache

---

### M5 – Detail & Editing (Day 6-7)
**Status:** ⏳ PENDING
- [ ] DetailView with markdown description, tags chips, and share sheet
- [ ] Inline edit for title, notes; persists to SwiftData

**Completion Criteria:** Edits survive app relaunch; share sheet works on iOS & Mac

---

### M6 – Settings Scene & AppStorage (Day 7-8)
**Status:** ⏳ PENDING
- [ ] Add .settings Scene; opens in separate window on iPad/Mac
- [ ] Theme picker (system / light / dark) via AppStorage
- [ ] Global sort option (date, title)

**Completion Criteria:** Changing settings instantly updates all windows

---

### M7 – Error Handling UX (Day 8-9)
**Status:** ⏳ PENDING
- [ ] Global ErrorBanner view modifier
- [ ] "Try Again" button triggers API retry
- [ ] Offline mode toast with cached timestamp

**Completion Criteria:** Simulate Airplane mode → graceful banner + retry works

---

### M8 – Adaptive Layout & Animations (Day 9-10)
**Status:** ⏳ PENDING
- [ ] Use .adaptive columns for Mac grid
- [ ] MatchedGeometryEffect for card → detail transition
- [ ] ReduceMotion & DynamicType audited

**Completion Criteria:** No layout breaks on 11-inch iPad Split View or Mac resizable window

---

### M9 – Testing Suite (Day 10-12)
**Status:** ⏳ PENDING
- [ ] 80%+ code coverage unit tests
- [ ] XCUITest: first-run flow, settings change, offline viewing
- [ ] Snapshot tests for light/dark themes

**Completion Criteria:** CI passes all tests on pushed PR

---

### M10 – Polish & Portfolio Assets (Day 12-14)
**Status:** ⏳ PENDING
- [ ] App Icon set, launch screen, marketing screenshots (iPhone & Mac)
- [ ] README with feature GIFs and architecture diagram
- [ ] Tag v1.0 release on GitHub

**Completion Criteria:** "FocusBoard v1.0" build archive ready for TestFlight / personal portfolio

---

## 🏗️ Current Project Structure
```
FocusBoard/
├── FocusBoard/
│   ├── FocusBoardApp.swift        ✅ SwiftData container setup
│   ├── ContentView.swift          ✅ NavigationSplitView foundation
│   └── Item.swift                 ⚠️  Basic model (needs enhancement)
├── FocusBoardTests/               ✅ Unit test target ready
├── FocusBoardUITests/             ✅ UI test target ready
└── PROJECT_ROADMAP.md             📋 This file
```

## 🎯 Next Steps
1. **Enhance SwiftData Models** - Upgrade Item model, add Task, Tag, Category models
2. **API Integration** - Choose external API and implement networking layer
3. **Offline Caching** - Implement FileManager-based cache with staleness logic
4. **Explore Tab** - Create TabView structure and list UI

## 🔧 Technical Stack
- **UI Framework:** SwiftUI
- **Data Persistence:** SwiftData
- **Architecture:** MVVM
- **Networking:** URLSession with async/await
- **Testing:** XCTest + XCUITest
- **Platforms:** iOS 17.0+, macOS 14.0+ (Mac Catalyst)
- **Tools:** Xcode 16.0+, SwiftLint

## 📚 Key Features Delivered
- [x] Cross-platform foundation (iOS + Mac Catalyst)
- [x] SwiftData integration
- [x] Test targets configuration
- [ ] External API integration with offline caching
- [ ] Multi-scene architecture with settings window
- [ ] Comprehensive error handling
- [ ] Adaptive layouts and animations
- [ ] Complete test coverage

---
*Last Updated: September 4, 2025*
*Status: Foundation Complete, Ready for Core Feature Development*
