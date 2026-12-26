# Brain Lab

Quick psychology tests you can run in your browser, with local score tracking and CSV export.

## Description

Brain Lab is a lightweight, zero-dependency web application built with vanilla HTML, CSS, and JavaScript for running quick cognitive and psychology benchmarks directly in the browser. It includes four interactive tests:

* **Reaction time:** Wait for the screen to turn green and click as fast as you can across 5 tries to measure response speed.
* **Stroop test:** Click the ink color of the displayed word—not what the word says—across 10 rounds to test selective attention and interference.
* **Digit span:** Remember sequences of flashing numbers starting at 3 digits and type them back to measure short-term working memory.
* **Word recall:** Memorize 8 words in 15 seconds, then type back as many as you remember.

All results are saved automatically in your browser's `localStorage` under **My results**, and you can export your history to CSV for spreadsheet analysis.

Live demo: [https://dhwaneet2319.github.io/brain-lab/](https://dhwaneet2319.github.io/brain-lab/)

## Screenshots

### Home Menu
![Brain Lab home menu](./screenshots/s1.png)

### Reaction Time
![Reaction time test](./screenshots/s2.png)

### Stroop Test
![Stroop test](./screenshots/s3.png)

### Digit Span
![Digit span test](./screenshots/s4.png)

### Word Recall
![Word recall test](./screenshots/s5.png)

## Getting Started

### Dependencies

* Any modern web browser (Chrome, Safari, Firefox, or Edge) with JavaScript and `localStorage` enabled
* Optional for local hosting: Python 3 (or any static file server) and Git

### Installing

* Clone the repository or download the ZIP archive from GitHub:
```bash
git clone [https://github.com/Dhwaneet2319/brain-lab.git](https://github.com/Dhwaneet2319/brain-lab.git)
cd brain-lab
```
* No packages, build steps, or file modifications are required.

### Executing program

* **Option 1 — Live site:** Open [https://dhwaneet2319.github.io/brain-lab/](https://dhwaneet2319.github.io/brain-lab/) in your browser.
* **Option 2 — Local server:** Start a simple static server from the project folder:
```bash
python3 -m http.server 8000
```
* Open `http://localhost:8000` in your browser (or open `index.html` directly).
* Pick a test (**Reaction time**, **Stroop test**, **Digit span**, or **Word recall**), complete it to save your score, and check **My results** to review or export your CSV data.

## Help

* **Scores are not saving between sessions:** Make sure you are not in Private/Incognito mode and that your browser allows `localStorage` for local files or the GitHub Pages origin.
* **CSV export does not download:** Check your browser's download permissions or run the app through `python3 -m http.server 8000` instead of opening `index.html` over `file://`.
* **Resetting saved history:** Clear site storage for the page in your browser's Developer Tools (Application -> Local Storage), or clear it from the browser console:
```js
localStorage.clear();
location.reload();
```

## License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details
