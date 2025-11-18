# Simple CAPTCHA Validation System

**Author:** Aragonda Harshitha
<h1>https://harshithaamca2025-rgb.github.io/Captcha/</h1>
<h2>Live link of this project</h2>

------------------------------------------------------------------------

This project is a simple and clean **CAPTCHA Validation System** built
using **HTML**, **CSS**, and **JavaScript**. It dynamically generates
CAPTCHA text inside a canvas element and validates the user's input. The
CAPTCHA also has an automatic expiry timer.

## 🚀 Features

-   Generates a random 6-character CAPTCHA
-   CAPTCHA displayed using HTML `<canvas>`
-   Option to refresh CAPTCHA manually
-   CAPTCHA expires automatically after 30 seconds
-   Visual countdown timer
-   Success and error messages
-   Responsive and minimal UI design

------------------------------------------------------------------------

## 📁 Project Structure

    project-folder/
    │-- index.html
    │-- style.css
    │-- script.js
    │-- README.md

------------------------------------------------------------------------

## 📄 How It Works

### 1. **generateCaptcha()**

-   Creates a random 6-character string
-   Draws the CAPTCHA text on the canvas
-   Resets and starts the countdown timer

### 2. **validateCaptcha()**

-   Compares the user-entered text with the generated CAPTCHA
-   Shows success or error message
-   Generates a new CAPTCHA if incorrect

### 3. **Timer System**

-   30-second timer resets on each CAPTCHA generation
-   When timer ends, CAPTCHA expires automatically

------------------------------------------------------------------------

## 🧪 Usage

1.  Open the `index.html` file in any browser.
2.  Enter the CAPTCHA shown.
3.  Click **Submit**.
4.  Refresh the CAPTCHA anytime using the ↻ button.

------------------------------------------------------------------------

## 🖼️ Screenshot (Optional)

*Add screenshots here if required.*

------------------------------------------------------------------------

## 📌 Technologies Used

-   **HTML5** (Canvas)
-   **CSS3**
-   **JavaScript (ES6)**

------------------------------------------------------------------------

## 👩‍💻 Author

**Aragonda Harshitha**

Feel free to modify or extend this code for learning or personal
projects.

------------------------------------------------------------------------

## 📜 License

This project is open-source and free to use.
