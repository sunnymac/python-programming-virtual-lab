<div align="center">

# Python Programming Virtual Lab

### Learn • Code • Visualize • Experiment • Understand

**Third Year B.E. (CE/IT)**  
Vidush Somany Institute of Technology and Research, Kadi  
Kadi Sarva Vishwavidyalaya

Created and maintained by **[Sanjay Makwana](https://github.com/sunnymac)**

![Version](https://img.shields.io/badge/version-1.0-blue) ![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white) ![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Runtime](https://img.shields.io/badge/runtime-Pyodide-306998) ![Access](https://img.shields.io/badge/access-free%20%26%20open-brightgreen)

**A free, interactive learning resource for students, educators and anyone interested in learning Python through hands-on programming.**

[Practicals](#practicals-covered) · [Online access](#access-the-virtual-lab-online) · [Run locally](#run-the-website-locally) · [For educators](#for-educators) · [Contribute](#contributing) · [Credits](#author-and-credits) · [License](#license)

</div>

## About the project

Learning a programming language involves more than memorizing syntax or copying programs. Students need to understand how instructions execute, how variables change, why errors occur and how different inputs affect the result.

The Python Programming Virtual Lab aims to bridge the gap between classroom theory and laboratory implementation through a beginner-friendly, self-paced learning experience. The portal follows the **20 laboratory practicals prescribed in the Python Programming syllabus of Kadi Sarva Vishwavidyalaya**, in their original sequence.

Students can explore concepts from scratch, follow worked examples, interact with visual simulations, edit and execute real Python programs, trace their execution and test their knowledge through quizzes and viva questions.

The project was created as an open educational initiative by **Sanjay Makwana** to make technical education more accessible and encourage learning through experimentation rather than simply copying programs. It is a companion to the [Soft Computing Interactive Learning Lab](https://sunnymac.github.io/soft-computing-virtual-lab/).

## Key features

- **20 complete interactive laboratory lessons** with syllabus-aligned aims, detailed concepts and procedures.
- **50 editable and downloadable Python programs**, including alternative approaches and sample inputs and outputs.
- **61 interactive MCQs** with feedback and **82 viva questions with answers** across the practicals.
- Live concept simulations with adjustable inputs, step-by-step execution, playback and reset controls.
- Actual Python 3 execution inside the browser using Pyodide and WebAssembly.
- Editable source code with standard input, console output, error reporting, Run, Stop, Reset, Copy and Download controls.
- Execution tracing with line events and local variable inspection to help students understand program behavior.
- Algorithms, high-level flowcharts, worked dry runs, common mistakes, practice exercises and quick revision material.
- Virtual text-file demonstrations, object-oriented programming examples and searching, sorting and hash-table visualizations.
- Searchable practical dashboard, lesson navigation, saved code drafts, completion tracking and progress export/import.
- Faculty Mode for projector-based teaching, light/dark themes, responsive layouts and printable lessons.
- No student account, paid API key, dedicated backend or local Python installation required for online use. An internet connection is needed to load the Python runtime initially.

## Practicals covered

| No. | Experiment | Interactive learning focus |
|:--:|---|---|
| 01 | [Python as a Programming Language](practical-1.html) | Language selection, readability, rapid prototyping and practical use cases |
| 02 | [String Functions](practical-2.html) | String manipulation, indexing, slicing and built-in methods |
| 03 | [List Functions and Methods](practical-3.html) | List modification, insertion, removal and ordering |
| 04 | [Flatten a Nested List](practical-4.html) | Nested structures, traversal, append and extend |
| 05 | [Remove Duplicate List Values](practical-5.html) | Membership testing, unique elements and order preservation |
| 06 | [Count Strings with Matching Ends](practical-6.html) | String length, first/last character comparison and counting |
| 07 | [Check a Palindrome List](practical-7.html) | Forward and reverse comparison of list elements |
| 08 | [Prime Numbers with filter()](practical-8.html) | Prime testing, predicates and filtering an iterable |
| 09 | [Range Summation with reduce()](practical-9.html) | Range generation, accumulator updates and functional programming |
| 10 | [Armstrong Numbers with map()](practical-10.html) | Digit extraction, powers, mapping and summation |
| 11 | [Find Multiple Tuple Items](practical-11.html) | Tuple indexing, membership, multiple targets and repeated occurrences |
| 12 | [Dictionary of Numbers and Squares](practical-12.html) | Key-value pairs, iteration and dictionary construction |
| 13 | [Remove a Dictionary Key](practical-13.html) | Key lookup, deletion and missing-key handling |
| 14 | [Check Whether All Dictionaries Are Empty](practical-14.html) | Truth values, empty collections and Boolean conditions |
| 15 | [Text File Reading Methods](practical-15.html) | Virtual files, read(), readline(), readlines() and file position |
| 16 | [Instance, Class and Static Methods](practical-16.html) | self, cls, decorators and method binding |
| 17 | [Class, Instance and Local Variables](practical-17.html) | Shared attributes, object-specific state and local scope |
| 18 | [Operator Overloading](practical-18.html) | Special methods and custom object operations |
| 19 | [Handle Multiple Exceptions](practical-19.html) | Exception types, handlers and error-control flow |
| 20 | [Searching, Sorting and Hash Tables](practical-20.html) | Linear/binary search, sorting algorithms, hashing and collision handling |

> The lesson links above point to source files within this repository. To use the interactive rendered pages and execute Python code, open the published GitHub Pages website or serve the project locally over HTTP.

## Access the virtual lab online

The website is designed for **GitHub Pages**, so students can access the lab directly in a modern web browser on a computer, tablet or smartphone.

**Expected website:** [https://sunnymac.github.io/python-programming-virtual-lab/](https://sunnymac.github.io/python-programming-virtual-lab/)

1. Open the published website link (or visit the [author's GitHub profile](https://github.com/sunnymac) to locate the repository).
2. Select any practical from the homepage.
3. Read the concepts, experiment with the simulator and run the Python programs.

The address above assumes the repository is named `python-programming-virtual-lab` and GitHub Pages has been enabled. The actual address depends on the repository name and deployment settings. A GitHub account is not required to visit a public GitHub Pages website.

## Run the website locally

### Option 1: Download ZIP (recommended for beginners)

1. Open this repository on GitHub.
2. Click **Code → Download ZIP**.
3. Extract the entire ZIP file to your computer.
4. Open the extracted folder containing `index.html`, `assets/` and `programs/`.
5. Start a local web server using the instructions below.
6. Open [http://localhost:8000](http://localhost:8000) in Chrome, Edge, Firefox or another modern browser.

### Option 2: Clone the repository

Copy the actual clone URL from **Code → HTTPS** on the repository page. For the suggested repository name:

```bash
git clone https://github.com/sunnymac/python-programming-virtual-lab.git
cd python-programming-virtual-lab
```

Start the local web server from this directory. Replace the example repository name if yours is different.

### Start a local web server (required for local Python execution)

If Python is installed on your computer, open a terminal in the repository folder and run:

```bash
python -m http.server 8000
```

On Windows, if the `python` command is unavailable, try:

```bash
py -m http.server 8000
```

On macOS or Linux, you may need `python3 -m http.server 8000` instead.

Visit [http://localhost:8000](http://localhost:8000) in your browser. Keep the terminal open while using the lab and press `Ctrl+C` to stop the server. A static server such as the VS Code Live Server extension can also be used.

> **Important:** Double-clicking `index.html` or a practical HTML file opens the website using the `file://` protocol. Lessons and many simulations may still appear, but the Python Web Worker can be blocked by browser security restrictions. If you see "Unable to create worker. Serve the website over HTTP or HTTPS", use the local server above or GitHub Pages. Python installation is not required when accessing the hosted website.

## How to use the learning portal

1. Choose a practical by reading its aim on the homepage.
2. Read the fundamental concepts and procedure in the given order.
3. Follow the worked examples and manual dry runs.
4. Change the inputs in the simulator and observe their effect on the result.
5. Use the step-by-step controls to understand intermediate calculations or program states.
6. Open the Python studio and select a program. Modify its code or supply your own input.
7. Click **Run code** to execute the program, or **Trace execution** to inspect how variables change.
8. Review errors, try alternative inputs and solve the related practice exercises.
9. Complete the quiz, revise the viva questions and mark the practical as completed.

Learning progress and code drafts are saved in the current browser where local storage is available. They do not automatically synchronize across devices or students. Use the progress export/import controls to back up or transfer supported progress data.

## For educators

Faculty members can use this resource in lectures, laboratory sessions, demonstrations and workshops.

Enable **Faculty Mode** to enlarge text and give the lesson more space for projector-based teaching. Use the Contents button to reopen the lesson navigation. Demonstrate programs with the Python studio and explain the intermediate execution states with the simulator and trace controls. Students can follow the same lessons on their own devices at their own pace.

The lab can support pre-lab preparation, live practical demonstrations, independent programming practice, error correction, viva preparation and revision. The quizzes are intended for self-assessment rather than secure examination administration.

Suggestions for improving explanations, examples, accessibility and syllabus alignment are welcome. Please retain the project acknowledgement when sharing material, and respect the applicable license and third-party rights.

## Execute Python programs

### Option 1: Run directly in the browser

The Python studio uses **Pyodide 0.27.6**, a Python runtime compiled to WebAssembly. A JavaScript Web Worker loads the interpreter and runs code on the student's device rather than sending it to a Python server. The first execution requires internet access to download the runtime from jsDelivr.

- Enter standard input before execution, one line for each `input()` call.
- Click Run code to see actual output, including Python exceptions.
- Click Trace execution to inspect line events and variables.
- Use Stop if a program runs for too long; the worker is terminated and can be restarted.
- Use Reset to restore the original example, or Copy/Download to save your program.

The JavaScript concept simulations are simplified educational models, distinct from actual Python execution. For the text-file practical, files created inside the browser belong to a virtual filesystem; they are not automatically saved to your computer. Enter literal `\n` where the example expects embedded line breaks.

### Option 2: Execute the downloadable laboratory programs

Install Python 3 on your computer if you prefer to work with a desktop interpreter, terminal or IDE. Open a terminal in the repository root and run a desired script, for example:

```bash
python programs/practical-01.py
python programs/practical-05.py
python programs/practical-15.py
python programs/practical-20.py
```

Additional examples follow the pattern `practical-NN-example-N.py`. The supplied programs use the Python standard library; no external Python packages are needed for these examples. Use the sample inputs provided in each lesson where applicable.

## Repository structure

```text
.
├── index.html                    # Homepage and practical selection
├── practical-1.html              # First practical
├── practical-2.html              # String functions
├── ...
├── practical-20.html             # Searching, sorting and hash tables
├── assets/
│   ├── style.css                 # Layout, themes, faculty and print styles
│   ├── app.js                    # Lessons, editor, navigation and progress
│   ├── lessons.js                # Lesson content, programs, quizzes and viva
│   ├── simulations.js            # Interactive concept models
│   ├── worker.js                 # Python runtime and execution tracing
│   └── favicon.svg               # Website icon
├── programs/                     # 50 standalone Python examples
│   ├── practical-01.py
│   ├── practical-01-example-2.py
│   ├── ...
│   └── practical-20-example-8.py
├── tests/
│   ├── fixtures.json             # Reference inputs and outputs
│   ├── verify.py                 # Program and Python tracing tests
│   └── verify-simulations.js     # Default simulator tests
├── .nojekyll                     # Static GitHub Pages support
└── README.md                     # Project documentation
```

To maintain the lab, edit lesson content in `assets/lessons.js`. When updating a program, keep its matching downloadable file and test fixture consistent. Shared interface behavior is in `assets/app.js`, simulations are in `assets/simulations.js`, and Python execution is handled by `assets/worker.js`.

## Deploy on GitHub Pages

1. Create a public repository or fork the existing repository where permitted.
2. Upload the complete website contents, including `index.html`, all practical pages, `assets/`, `programs/`, `tests/` and `.nojekyll`. Keep `index.html` at the repository root.
3. Navigate to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the `main` branch (or the branch containing the site) and `/ (root)`.
6. Click **Save** and open the URL shown in Pages after deployment succeeds.
7. Open a practical and test both Run code and Trace execution. Check the virtual file example in Practical 15 and the algorithms in Practical 20.

No build command or separate Python backend is required. When updating an older version, back up the existing site and keep the HTML, CSS, JavaScript and Python examples together. To replace only this documentation, upload the updated `README.md` to the repository root and commit it.

## Verification and educational limitations

- The supplied reference programs and native Python tracing implementation were tested during development, together with default simulator models and JavaScript syntax. The public deployment and actual browser/CDN execution still require end-to-end verification.
- Run the following commands from the repository root to reproduce the provided checks (Python and Node.js are needed only for these developer tests):

  ```bash
  python tests/verify.py
  node tests/verify-simulations.js
  node --check assets/app.js
  node --check assets/worker.js
  ```

- The interpreter requires HTTP or HTTPS and initial internet access. Fully offline Python execution is not guaranteed. The first run can take longer because the runtime must load.
- Execution is limited to 12 seconds after initialization, with a 90-second initialization timeout. Tracing retains the first 800 events; console output is limited. Complex or long-running programs may exceed these teaching-oriented limits.
- The browser runtime is not a hardened security sandbox. Run only code you trust. Some desktop libraries, system operations and packages may not work as they do in a native Python environment.
- Practical 4 corrects an inconsistency in the printed syllabus example: the flattened output cannot contain a value that is absent from the input. Practical 11 covers multiple tuple retrieval and search interpretations. Practical 20 groups searching, sorting and hashing within the single prescribed practical.
- Practical 20 provides visual models for linear and binary search, bubble, selection and insertion sort, and separate-chaining hash tables. Merge sort and quick sort are included as executable Python examples with trace support.
- This is an independent educational resource aligned with the university syllabus, not an official university publication. Students should follow their faculty's instructions for laboratory submissions and assessment.

## References

- Kadi Sarva Vishwavidyalaya, Faculty of Engineering & Technology, Python Programming syllabus, laboratory experiment list (2019–20 curriculum).
- [Official Python tutorial](https://docs.python.org/3/tutorial/)
- [Python standard library](https://docs.python.org/3/library/)
- [Pyodide documentation](https://pyodide.org/en/0.27.6/usage/quickstart.html)
- [Web Workers — MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)
- [GitHub Pages documentation](https://docs.github.com/en/pages)
- [Companion Soft Computing Interactive Learning Lab](https://sunnymac.github.io/soft-computing-virtual-lab/)

## Contributing

Contributions from students, faculty members, developers and researchers are welcome. You can help by reporting bugs, correcting programming explanations, improving accessibility, adding syllabus-relevant examples or suggesting improvements to the interactive activities.

1. Fork the repository.
2. Create a branch for your changes.
3. Make and test the changes locally.
4. Submit a pull request with a clear description of the improvement.

For a bug report, open an issue and include the practical number, section, expected result, actual result, sample input and browser details. Please avoid including personal student information or confidential code.

## Author and credits

**Sanjay Makwana**  
Educator | Computer Engineering | Artificial Intelligence & Machine Learning  
Vidush Somany Institute of Technology and Research, Kadi  
Kadi Sarva Vishwavidyalaya

GitHub: **[sunnymac](https://github.com/sunnymac)**

Project concept, educational direction, curriculum alignment and maintenance: Sanjay Makwana. The learning material and website were developed with AI-assisted drafting and coding.

The laboratory aims are based on the Python Programming syllabus of Kadi Sarva Vishwavidyalaya. Acknowledgement is also due to the Python, Pyodide and open web communities whose tools make interactive browser-based learning possible.

If you use this project in a classroom, workshop, assignment or related educational resource, the following acknowledgement is appreciated:

> Makwana, Sanjay (2026). *Python Programming Virtual Lab, Version 1.0*. GitHub: https://github.com/sunnymac.

## License

The lab is freely accessible for learning and teaching. The original Python lab release does not include a separate license file or an explicit license grant. Please refer to any license subsequently published by the repository owner for permission to copy, modify or redistribute the original code and learning materials. Third-party software, university syllabus content and trademarks remain subject to their respective owners' rights and terms.

## Support the project

If this resource helped you learn Python, prepare for an examination, perform a laboratory experiment or teach a class, please consider:

- ⭐ **Starring this repository** on GitHub to show your support.
- Sharing it with your classmates, students and fellow educators.
- Suggesting improvements to examples, simulations and programming exercises.
- Reporting issues or contributing corrections.
- Following [Sanjay Makwana on GitHub](https://github.com/sunnymac) for future projects.

Your feedback and support can help make this resource more useful for future learners.

---

<div align="center">

**Knowledge grows when we share it.**

Created for students. Open to everyone.

Made with a commitment to accessible education by **[Sanjay Makwana](https://github.com/sunnymac)**.

</div>
