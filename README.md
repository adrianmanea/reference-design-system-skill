# Reference Design System Generator — Mobile Claude Code Skill

### Generate a complete mobile design system — tokens, motion, components and guidelines — from any design reference

<p>
  <img src="https://img.shields.io/badge/Claude_Code-black?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/Skill-blue?style=flat-square" alt="Skill">
  <img src="https://img.shields.io/badge/iOS_·_Android_·_Cross--platform-purple?style=flat-square" alt="iOS, Android, Cross-platform">
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT License">
</p>

> Drop in app screenshots, a brand PDF, a Figma link or your theme code, and get 4 markdown files that AI coding tools (Claude Code, Cursor, Copilot) can build a consistent iOS, Android, React Native or Flutter app from.

A Claude Code skill that turns any reference material into mobile-first design system documentation. It covers what web-oriented design systems leave out: light/dark themes, Dynamic Type, safe areas, springs and transitions, haptics, gestures, platform conventions, and screen-level patterns.

## The Problem

Mobile apps are defined as much by how they **move and feel** as by how they look. Design references show you colors and layouts, but the details that make an app feel native (spring curves, sheet detents, haptic feedback, edge-swipe back, Dynamic Type reflow) are rarely written down. AI coding tools then fall back to generic defaults.

## The Solution

One command. Four documents. From any design reference.

```
/reference-design-system
```

## What It Generates

| File | Contents |
|------|----------|
| **design.md** | Colors (light + dark), typography with iOS / Material mapping and Dynamic Type, spacing, shape (continuous corners), elevation & blur materials, interaction states, layout & system UI (safe areas, bars), icons, imagery, token → SwiftUI / Compose / RN mapping |
| **design-motion.md** | Motion principles, easing curves, durations, **springs with SwiftUI / Compose / Reanimated / Flutter values**, screen transitions (push, sheet, hero), micro-interactions, gesture-driven motion, scroll-linked effects, loading motion, Lottie, **haptics map**, Reduce Motion fallbacks |
| **design-guidelines.md** | Accessibility (contrast, touch targets, Dynamic Type, VoiceOver / TalkBack, system settings), gestures, **iOS vs Android conventions**, content design, do's & don'ts |
| **design-components.md** | 50+ mobile components with sizes, states, motion and haptic specs, plus **screen patterns** (onboarding, auth, list → detail, paywall, empty states…) |

## How It Works

```
Step 1  Provide any design references (screenshots, PDFs, links, text, code)
Step 2  Detect target platform(s) and convert screenshot pixels to pt/dp
Step 3  Analyze the design language: color, type, spacing, shape, components, patterns
Step 4  Extract motion from Lottie / Figma / code, or infer it from platform + brand personality
Step 5  Generate 4 structured markdown files and write them to your project
```

### Accepted Inputs

| Type | Examples |
|------|----------|
| Images | App screenshots, App Store / Play Store screenshots, mockups, design tool exports |
| PDFs | Brand guidelines, style guides, motion specs |
| Links | Design system docs, component libraries, store listings, Figma files |
| Text | Descriptions of the design language, brand personality, desired motion feel |
| Code | SwiftUI / UIKit themes, Compose `MaterialTheme`, React Native / Expo themes, Flutter `ThemeData`, token JSON, Lottie JSON |

### Platform-Aware

The skill detects whether your references are iOS, Android or cross-platform (status bar, home indicator, typeface, controls, code) and writes values accordingly:

- **iOS** → `pt`, Apple text styles, SF Symbols, materials, `.spring(response:dampingFraction:)`
- **Android** → `dp` / `sp`, Material 3 roles, `md.sys.*` tokens, `spring(dampingRatio, stiffness)`
- **Cross-platform** → shared tokens with iOS / Android columns wherever the platforms differ

Every spring comes with values for each platform's API (mass = 1):

| Response | Damping | SwiftUI | Compose | Reanimated / Flutter |
|---------:|--------:|---------|---------|----------------------|
| 0.35s | 0.85 | `.spring(response: 0.35, dampingFraction: 0.85)` | `spring(0.85f, 322f)` | `stiffness 322, damping 30.5` |
| 0.5s | 0.7 | `.bouncy` | `spring(0.7f, 158f)` | `stiffness 158, damping 17.6` |

### Component Coverage

| Category | Components |
|----------|-----------|
| **Actions** | Button, Icon Button, FAB, Segmented Control, Bottom Toolbar, Context Menu, Action Sheet, Swipe Actions |
| **Input** | Text Field, Search, Secure Field, OTP Input, Checkbox, Radio, Switch, Slider, Stepper, Wheel / Date Picker, Menu Select, Filter Chips, Rating |
| **Navigation** | Navigation Bar (large title), Tab Bar / Bottom Nav, Nav Rail / Sidebar, Drawer, Top Tabs, Page Control |
| **Containment** | Card, Lists & Cells, Bottom Sheet (detents), Modal, Alert / Dialog, Popover, Tooltip, Disclosure, Carousel |
| **Data Display** | Avatar, Badge, Tag / Chip, Media, Icon, Stat, Chart, Timeline, Story Ring, Skeleton |
| **Feedback** | Progress, Activity Indicator, Pull to Refresh, Toast / Snackbar, Banner, In-App Notification, Empty / Error / Offline States |
| **Screen Patterns** | Splash, Onboarding, Auth, Permission Priming, Feed, List → Detail, Search, Forms, Settings, Profile, Paywall, Media Viewer |

## Install

```bash
# Clone into your project's .claude/skills directory
git clone https://github.com/adrianmanea/reference-design-system-skill.git .claude/skills/reference-design-system
```

```bash
# Or install it for all projects
git clone https://github.com/adrianmanea/reference-design-system-skill.git ~/.claude/skills/reference-design-system
```

Or copy `SKILL.md` into `.claude/skills/reference-design-system/`.

## Usage

```
/reference-design-system                 # generates in current directory
/reference-design-system ./docs/design/  # custom output path
```

Then provide your references: drag and drop screenshots, paste links, or describe the app's look and feel.

## Requirements

| Requirement | Required | Notes |
|-------------|:--------:|-------|
| Claude Code | ✅ | Latest version recommended |
| Design references | ✅ | Any combination of screenshots, PDFs, links, text, or code |

## License

MIT License — see the [LICENSE](LICENSE) file for details.

## Credits

Adapted for mobile from [design-system-skill](https://github.com/albertzhangz10/design-system-skill) by Albert Zhang. The 3-file structure and `design.md` format come from that project, which was inspired by [Google Stitch design.md](https://stitch.withgoogle.com/docs/design-md/overview).
