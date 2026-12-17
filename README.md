# OCR Practice Manager

This workspace contains a small question bank pipeline:

- `web_extract.py` extracts structured questions from `problems src/practice.html`
- `extract_test_questions.py` extracts all questions from `problems src/test.html`
- `practice_manager.py` manages the generated `practice_questions.json`

## Files

- `practice_questions.json`: structured question data
- `practice_manager.py`: interactive terminal tool for recording answers and self-testing
- `web_extract.py`: HTML extractor that builds the JSON file from the exported practice page
- `extract_test_questions.py`: HTML extractor for the paginated test-style page

## Requirements

Create and use the project virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## Regenerate the question bank

If you update the HTML export, rebuild the JSON with:

```bash
python3 web_extract.py
```

This reads `problems src/practice.html` by default and writes `practice_questions.json`.

If you want to extract from another HTML export, pass the path explicitly:

```bash
python3 web_extract.py "problems src/simulated self-test 1.html" -o practice_questions.json
```

The same command works with other exports, such as `problems src/another practice.html`.
Those HTML files are exported from the "作业" section on `chaoxing.com` and contain all the questions and answers in a single page.
To get those HTML files, login and open developer tools in your browser, switch to the "Network" tab, and refresh the page, and look for the HTML file for this page (typically the topest request in the network tab).

## Extract `test.html`

If you have the single-question paginated export in `problems src/test.html`, use the dedicated extractor:

```bash
python3 extract_test_questions.py
```

By default, it reads `problems src/test.html` and writes `all_questions_raw.json`.

If the page needs an authenticated session, pass the cookie header explicitly:

```bash
python3 extract_test_questions.py --cookie "SESSION=..." -o all_questions_raw.json
```

You can also point it at another exported HTML file explicitly:

```bash
python3 extract_test_questions.py --html "problems src/test.html" --cookie "SESSION=..." -o all_questions_raw.json
```

Those HTML files are exported from the "自测" section on `chaoxing.com` and contain all the questions, but only one question per page. To retrieve the answer, it's necessary to click the "查看答案" button on each page.
However, the extractor can request the questions and answers automatically if you provide a valid cookie header. To get the cookie header, login and open developer tools in your browser, switch to the "Network" tab, and refresh the page, and look for the HTML file for this page (typically the topest request in the network tab), then copy the `cookie` header from that request.
One of the question page HTML is required for the extractor to parse the question structure, but the extractor will request all other pages automatically, and if the scrapping is failed by some reason and doesn't fetch all the answer, you can run the extractor again and it will continue to fetch the missing answers.
Also, the extractor can check for each question to see if the answer is already stored in `practice_questions.json`, otherwise, it will fetch the answer from the web page automatically.

## Practice Manager

Run the interactive manager from the project root:

```bash
python3 practice_manager.py
```

By default, it reads `practice_questions.json`. If you want to use a different JSON question set, pass it with `--data`:

```bash
python3 practice_manager.py --data "practice_questions_backup.json"
```

You can also pass a mode explicitly:

```bash
python3 practice_manager.py --mode fill
python3 practice_manager.py --mode test
python3 practice_manager.py --mode final
```

### Mode 1: Fill Answers

Use this mode to search for a question, select it, and store the correct answer in `practice_questions.json`.

Workflow:

1. Search by keyword or question number.
2. Pick one result from the match list.
3. Enter the correct answer.
4. The script saves it into the JSON file.

It accepts either:

- `A`, `B`, `C`, `D`
- the option text itself, for example `刘伯承、邓小平`

### Mode 2: Self-Test

Use this mode to practice questions that already have an answer saved.

Behavior:

- The script randomly shows one question at a time.
- You type your answer.
- It compares your input against the saved answer.
- Wrong attempts increment `wrong_count`.
- Questions that are answered correctly several times in a row are marked as remembered and appear less often later.

### Mode 3: Final Test

Use this mode to run a complete final review.

Behavior:

- Every question with a saved answer is shown once in random order.
- After the first round finishes, only the questions answered incorrectly in that round are shown again.
- The review stops after that second pass.

## Stored Fields

Each question in `practice_questions.json` includes:

- `number`: question number
- `type`: question type
- `stem`: question stem
- `options`: multiple-choice options
- `answer`: saved correct answer
- `wrong_count`: how many times you got it wrong in self-test
- `correct_streak`: consecutive correct answers
- `remembered`: whether the question has been marked as remembered

## Tips

- Use `q`, `quit`, `exit`, or `back` to leave a prompt.
- If you want to start over, edit `practice_questions.json` and clear the stored answer/state fields for selected questions.
- The self-test mode keeps remembered questions in rotation, but reduces how often they appear.
