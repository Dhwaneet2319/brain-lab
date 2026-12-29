# Brain Lab

simple psychology tests you can play in your browser with saved scores and csv download

live site: https://dhwaneet2319.github.io/brain-lab/

## Description

Brain Lab is a small web app i made with plain html css and js so you can run a few quick brain tests right in your browser without signing up or installing anything. Theres 4 tests in it:

- Reaction time - wait for the box to turn green then click as fast as you can, you get 5 tries
- Stroop test - click the color of the text instead of what the word actually says for 10 rounds
- Digit span - numbers flash on the screen starting at 3 digits and you have to type them back
- Word recall - you get 15 seconds to memorize 8 words and then type as many as you remember

Whenever you finish a test your score gets saved to localStorage automatically. You can click My results to see your past scores and download them as a csv file if you want to open them in excel or sheets.

## Screenshots

Home menu:
![Brain Lab home menu](./screenshots/s1.png)

Reaction time:
![Reaction time test](./screenshots/s2.png)

Stroop test:
![Stroop test](./screenshots/s3.png)

Digit span:
![Digit span test](./screenshots/s4.png)

Word recall:
![Word recall test](./screenshots/s5.png)

## Getting Started

### Dependencies

- any normal browser like chrome safari firefox or edge with javascript and localStorage enabled
- git and python 3 only if you want to run it locally

### Installing

- clone the repo or download the zip from github
```bash
git clone [https://github.com/Dhwaneet2319/brain-lab.git](https://github.com/Dhwaneet2319/brain-lab.git)
cd brain-lab
```
- nothing to install and no build step needed

### Executing program

- easiest way is just opening the live link https://dhwaneet2319.github.io/brain-lab/
- to run it on your own laptop you can open `index.html` directly or run a local server in the folder:
```bash
python3 -m http.server 8000
```
- open `http://localhost:8000` in your browser
- pick one of the 4 tests, finish it and check My results to see your scores or export csv

## Help

- scores not saving: if your in incognito/private mode or have storage blocked localStorage wont keep your scores after closing the tab
- csv download not working locally: some browsers block downloads when you open `index.html` straight from finder so try running `python3 -m http.server 8000` instead
- clearing all saved scores: open the browser console and run:
```js
localStorage.clear();
location.reload();
```

## License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details
