# EasyBrowser 🌐

A minimalist, allow-listed iOS web browser built with **UIKit**, **WebKit (`WKWebView`)**, and **Storyboards** as part of Paul Hudson's **100 Days of Swift** (Project 4).

EasyBrowser opens with a list of approved websites, loads each site in a custom `WKWebView` with live progress tracking via Key-Value Observing (KVO), blocks navigation to unapproved domains, and includes full navigation controls.

---

## 📱 App Screens

<table>
  <tr>
    <td align="center">
      <strong>Website List (<code>WebsitesViewController</code>)</strong><br />
      <img src="screenshots/list.png" alt="EasyBrowser Website List Screenshot" width="240" />
    </td>
    <td align="center">
      <strong>Browser View &amp; Toolbar</strong><br />
      <img src="screenshots/browser.png" alt="EasyBrowser Web View Screenshot" width="240" />
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Open Page Sheet</strong><br />
      <img src="screenshots/open.png" alt="EasyBrowser Open Sheet Screenshot" width="240" />
    </td>
    <td align="center">
      <strong>Blocked Domain Alert</strong><br />
      <img src="screenshots/blocked.png" alt="EasyBrowser Blocked URL Screenshot" width="240" />
    </td>
  </tr>
</table>

---

## ✨ Features & Challenges Completed

- **Custom `WKWebView` Root (`loadView`)**: Programmatically sets a `WKWebView` as the controller's root view with swipe back/forward gestures (`allowsBackForwardNavigationGestures = true`).
- **Live Page Title & Progress Tracking**: Updates the navigation title from `webView.title` on `webView(_:didFinish:)` and tracks `WKWebView.estimatedProgress` using KVO (`addObserver` / `observeValue`) inside a `UIToolbar` `UIProgressView`.
- **Challenge 1 — Blocked Domain Alert**:
  - Intercepts navigation requests in `webView(_:decidePolicyFor:decisionHandler:)` and shows a `"Blocked"` `UIAlertController` when a disallowed host is requested (ignoring `nil` / `about:blank` hosts).
- **Challenge 2 — Back & Forward Toolbar Controls**:
  - Added **Back** (`webView.goBack`) and **Forward** (`webView.goForward`) `UIBarButtonItem`s alongside the progress bar and **Refresh** button (`webView.reload`) in the bottom toolbar, scoped cleanly via `viewWillAppear` / `viewWillDisappear`.
- **Challenge 3 — Initial Website Table View**:
  - Replaced the initial browser screen with `WebsitesViewController` (`UITableViewController`) as the Navigation Controller's root, pushing `ViewController` (`Storyboard ID: "Browser"`) with the selected domain and isolating `navigationItem` opaque bar styling so returning to the list keeps its large title intact.

---

## 🛠 Tech Stack & Concepts

- **Language:** Swift 5
- **Frameworks:** UIKit, WebKit (`WKWebView`, `WKNavigationDelegate`), Interface Builder (`Main.storyboard`)
- **Key Concepts:**
  - `loadView()` & programmatic `WKWebView` embedding
  - `WKNavigationDelegate` (`didFinish`, `decidePolicyFor`)
  - Key-Value Observing (`#keyPath(WKWebView.estimatedProgress)`, `observeValue`)
  - `UINavigationController`, `navigationItem` per-screen bar appearance (`UINavigationBarAppearance`), and `UIToolbar` lifecycle (`isToolbarHidden`)
  - `UIAlertController` action sheets & alerts

---

## 🚀 Getting Started

### Prerequisites

- macOS with Xcode installed
- iOS Simulator or physical iOS device

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/selva7378/EasyBrowserUI.git
   cd EasyBrowser
   ```

2. **Open the project in Xcode:**
   ```bash
   open EasyBrowser.xcodeproj
   ```

3. **Run the App:**
   - Select your target simulator or connected iOS device in Xcode.
   - Press `Cmd + R` to build and run.

---

## 📂 Project Structure

```text
EasyBrowser/
├── EasyBrowser.xcodeproj          # Xcode project configuration
├── EasyBrowser/                   # Source files
│   ├── AppDelegate.swift          # Application lifecycle delegate
│   ├── SceneDelegate.swift        # Scene lifecycle delegate
│   ├── WebsitesViewController.swift # Initial website list (UITableViewController)
│   ├── ViewController.swift       # WKWebView browser, KVO progress & URL filtering
│   ├── Base.lproj/
│   │   ├── Main.storyboard        # Navigation stack, Table View & Browser scenes
│   │   └── LaunchScreen.storyboard
│   ├── Assets.xcassets            # App icon & accent color
│   └── Info.plist                 # Scene & bundle configuration
├── screenshots/                   # Page screenshots for documentation
│   ├── list.png
│   ├── browser.png
│   ├── open.png
│   └── blocked.png
└── README.md                      # Project documentation
```

---

## 👤 Author

- **Selva Ganesh** - [GitHub](https://github.com/selva7378)
