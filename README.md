# 🔐 Random Password Generator

A clean, responsive password generator built with HTML, CSS, and  JavaScript. It creates 12-character passwords containing uppercase letters, lowercase letters, numbers, and symbols, with one-click clipboard copying.

## 📖 Overview

Random Password Generator helps users create stronger passwords without manually combining character types. Each generated password includes at least one uppercase letter, one lowercase letter, one number, and one symbol before the remaining positions are filled from the complete character set.

The application runs entirely in the browser and requires no framework, package installation, account, database, or backend service.

## ✨ Features

- 🔑 Generate a random 12-character password
- 🔠 Guarantee at least one uppercase letter
- 🔡 Guarantee at least one lowercase letter
- 🔢 Guarantee at least one numeric character
- 🔣 Guarantee at least one special character
- 📋 Copy the generated password to the clipboard
- ✅ Show feedback after a successful copy
- ⚠️ Report clipboard-copy failures
- 📱 Provide a clean interface for desktop and mobile browsers
- 🚀 Run without third-party libraries or build tools

## 🧰 Tech Stack

| Technology | Purpose |
| --- | --- |
| 🌐 HTML5 | Defines the heading, password display, copy control, and generate button |
| 🎨 CSS3 | Provides layout, colors, typography, spacing, and responsive sizing |
| ⚙️ JavaScript | Generates passwords and coordinates clipboard copying |
| 📋 Clipboard API | Copies generated passwords to the system clipboard |

## 🌟 Project Highlights

- **Character-type coverage:** Every generated password contains all four supported character categories.
- **One-click generation:** A complete password is produced instantly.
- **Clipboard support:** Users can copy the result without manually selecting it.
- **Single-page implementation:** Markup, styling, and application logic live in one HTML file.
- **Zero dependencies:** No external JavaScript packages or frameworks are required.
- **Static deployment:** The project can be hosted on any static website platform.
- **Beginner-friendly code:** The generation algorithm is compact and easy to follow.

## 🏗️ System Architecture

The application uses a client-side architecture. User actions trigger JavaScript functions that generate a password or send the current value to the browser Clipboard API.

```mermaid
flowchart LR
    U["👤 User"] --> UI["🖥️ Generator Interface"]
    UI --> PG["⚙️ Password Generator"]
    PG --> CS["🔠 Character Sets"]
    CS --> P["🔑 Generated Password"]
    P --> D["🧾 Password Display"]
    D --> CA["📋 Clipboard API"]
    CA --> U
```

### 🧩 Main Components

| Component | Responsibility |
| --- | --- |
| 🧾 Password field | Displays the generated password |
| 🎲 Generate button | Calls `createpassword()` to create a new value |
| 📋 Copy icon | Calls `copy()` to copy the displayed password |
| 🔠 Character sets | Provide uppercase, lowercase, number, and symbol pools |
| ⚙️ `createpassword()` | Guarantees category coverage and fills the remaining characters |
| 📎 `copy()` | Selects the field and writes its value to the clipboard |

## 🔄 Application Workflow

```mermaid
flowchart TD
    A["🚀 Open application"] --> B["🎲 Select Generate Password"]
    B --> C["🔠 Add one uppercase character"]
    C --> D["🔡 Add one lowercase character"]
    D --> E["🔢 Add one number"]
    E --> F["🔣 Add one symbol"]
    F --> G["🔁 Fill remaining positions"]
    G --> H["🧾 Display 12-character password"]
    H --> I{"📋 Copy selected?"}
    I -- "Yes" --> J["📎 Write password to clipboard"]
    J --> K{"✅ Copy successful?"}
    K -- "Yes" --> L["🎉 Show success message"]
    K -- "No" --> M["⚠️ Show failure message"]
    I -- "No" --> B
```

### 🪜 Step-by-Step Flow

1. The user opens `password_generator.html`.
2. Selecting **Generate Password** starts `createpassword()`.
3. The function adds one character from each required category.
4. Random characters fill the remaining positions until the length reaches 12.
5. The completed password appears in the display field.
6. Selecting the copy icon starts `copy()`.
7. The Clipboard API copies the current value and reports success or failure.

## 📁 Project Structure

```text
password_generator-main/
├── password_generator.html    # Interface, styles, and application logic
├── generate.png               # Generate-button icon
├── copy.png                   # Clipboard-copy icon
└── README.md                  # Project documentation
```

## 🚀 Getting Started

### ✅ Prerequisites

A modern browser such as Chrome, Edge, Firefox, or Safari is all that is required.

### 📥 Installation

1. Download or clone the project.
2. Keep the two PNG assets beside `password_generator.html`.
3. Open `password_generator.html` in your browser.

No dependency installation or compilation step is necessary.

### 🖥️ Optional Local Server

Clipboard access works most reliably in a secure context or on `localhost`. Serve the project directory locally if copying is restricted when opening the HTML file directly:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/password_generator.html`.

## 🎯 Usage

1. Select **Generate Password**.
2. Review the generated value in the password field.
3. Select the copy icon to place it on the clipboard.
4. Paste the password into the intended application.
5. Generate a new password whenever another unique value is needed.

## 📸 Screenshots

### 🏠 Main Generator Interface

![Random Password Generator interface](password-generator.png)

### 🔑 Generated Password

## 🎬 Demo Video

[▶️ Watch the Password Generator demonstration](password_generator_demo.mp4)


## 🔐 Security Considerations

- The current implementation uses `Math.random()`, which is not designed for cryptographic security.
- Do not rely on the generated values to protect high-value production accounts in the current version.
- A security-focused implementation should generate values with `crypto.getRandomValues()`.
- The fixed length of 12 characters could be made configurable and increased for stronger passwords.
- The generated password field is editable; marking it `readonly` would prevent unintended changes.
- Avoid logging, storing, or transmitting generated passwords.

## ♿ Accessibility Considerations

- Add an accessible label to the password field.
- Replace the clickable copy image with a semantic button.
- Add descriptive alternative text or `aria-label` attributes to icon controls.
- Provide visible keyboard focus indicators.
- Replace alert dialogs with an inline, screen-reader-friendly status message.

## 🔮 Future Improvements

- 🛡️ Replace `Math.random()` with `crypto.getRandomValues()`
- 📏 Allow users to choose the password length
- 🎛️ Add toggles for uppercase, lowercase, numbers, and symbols
- 📊 Display an estimated password-strength indicator
- 👁️ Add show and hide controls for the password
- ♿ Improve keyboard and screen-reader accessibility
- 💬 Replace alerts with non-blocking status notifications
- 📱 Refine the interface for very small mobile screens
- 🧪 Add automated tests for length and character-category guarantees
- 🌗 Provide light and dark themes

## 🙏 Acknowledgements

- Built with standard web technologies and browser APIs.
- Generate and copy graphics are included as local project assets.
- Thanks to the web-development and security communities for educational resources on password generation and browser security.

## 👨‍💻 Author

**Ravi Kumar Sharma**

Created as a frontend web-development project demonstrating random value generation, DOM updates, event-driven interactions, and clipboard integration.

## 📄 License

This project is intended for educational and personal use. Add a `LICENSE` file before publishing or redistributing it under a specific open-source license.

