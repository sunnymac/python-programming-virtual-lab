# Python Programming Virtual Lab

**Designed & Developed by Prof. Sanjay Makwana**  
Vidush Somany Institute of Technology and Research, Kadi · Kadi Sarva Vishwavidyalaya  
Third Year B.E. (CE/IT)

A free, browser-based self-learning lab covering the 20 prescribed practicals in the university Python Programming syllabus (2019–20 curriculum, laboratory experiment list on page 4). The layout follows the companion [Soft Computing Virtual Lab](https://sunnymac.github.io/soft-computing-virtual-lab/). No additional practicals or unrelated projects are included.

## Publish with GitHub Pages

1. Extract the ZIP on your computer.
2. Create a **public** GitHub repository named `python-programming-virtual-lab` (or use any name you prefer).
3. Open the repository, choose **Add file → Upload files**, and upload the **contents** of the extracted folder. The `index.html` file must be at the repository root, alongside `assets/`, `programs/`, `README.md` and the other HTML files. Commit the changes to `main`.
4. In the repository, open **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, then select `main` and `/ (root)`, and save.
5. When GitHub reports a successful deployment, open the URL shown in Pages settings. For the `sunnymac` account and the suggested repository name, the expected address is `https://sunnymac.github.io/python-programming-virtual-lab/`.
6. Open Practical 5 and press **Run code**. Then press **Trace execution** and step through the variables. Check Practical 15 (virtual files) and Practical 20 (algorithm visualizer). Use **Stop** to test cancellation of a long-running program.

No build step, API key, database, server or package installation is necessary for deployment. All site paths are relative, so repository subpaths are supported.

## Preview on your computer

The lessons, quizzes and simulations use static HTML/CSS/JavaScript. For the Python worker, serve the folder over HTTP or HTTPS instead of double-clicking an HTML file.

If Python is already installed, open a terminal in this folder and run:

```sh
python -m http.server 8000
```

Visit `http://localhost:8000/`. Stop the server with Ctrl+C. Alternatively, use a static development server such as VS Code Live Server.

## Learning experience

- 20 individual practical pages; sidebar contents, previous/next links and searchable dashboard.
- Detailed concepts, procedures, high-level flowcharts, worked dry runs, common mistakes, practice tasks and quick revision tables.
- 50 downloadable and editable Python examples, with verified sample output.
- One concept simulator per practical, with custom inputs and step/play/reset controls. Practical 20 includes linear and binary search, bubble/selection/insertion sorting and separate-chaining hash table visualization. Merge and quick sort are also available in the actual Python editor with trace execution.
- Live Python studio using Pyodide 0.27.6 in a Web Worker, with standard input, stdout/stderr, exceptions, reset, copy, download, stop and a line-event trace with local variables.
- Interactive quizzes, collapsible viva answers, completion checklist, progress export/import, saved drafts, light/dark mode and enlarged faculty mode.

## How execution works

The first Run or Trace action loads a pinned Pyodide runtime from jsDelivr; internet access is required to obtain the runtime. The interpreter runs locally in the student's browser, not on a Python server. Concept simulations are simplified JavaScript models, clearly labelled as such. Actual code execution and tracing use Python. Standard input is pre-entered one line per `input()` call; it is not an interactive terminal prompt. Use literal `\n` in the file-reading practical input to represent line breaks.

A running program is stopped by terminating its worker. Execution is limited to 12 seconds after runtime initialization, with a 90-second initialization timeout; traces retain the first 800 events and console output is capped. Restarting a worker reloads the interpreter. Python files created inside the browser are virtual, not automatically saved to the student's computer. State from earlier programs may persist in the worker's virtual filesystem, but each run starts with a fresh Python global namespace. Downloaded examples can also be run in a desktop Python 3 interpreter.

Only execute code you trust. The worker keeps typical loops from blocking the user interface, but is not a hardened security sandbox, and browser-based quizzes are not a secure examination system. Progress is stored locally, not on a central faculty dashboard. Use Export progress to back it up.

## Maintain the content

- `index.html`: home page.
- `practical-1.html` … `practical-20.html`: individual entry points.
- `assets/lessons.js`: all lesson content, examples, sample inputs, outputs, quiz answers and viva material.
- `assets/app.js`: page rendering, studio, quizzes and progress logic.
- `assets/simulations.js`: interactive models.
- `assets/worker.js`: Python runtime and trace capture.
- `assets/style.css`: visual theme and responsive/faculty/print layouts.
- `programs/`: standalone source files for all examples.
- `tests/`: reproducible verification scripts and expected outputs.

To edit an example, update its code, input and output in `assets/lessons.js` as well as its matching file in `programs/` and the corresponding fixture in `tests/fixtures.json`. Keep identifiers and filenames consistent. The author credit is in `assets/app.js` and page metadata. Change the institution or credit text there if desired.

## Syllabus interpretation

The 20 aims follow the university's published practical list in sequence, using concise paraphrases. Practical 4 corrects the printed example: a value of 7 cannot appear in the flattened result unless it was present in the input. Practical 11 covers retrieving multiple tuple positions, searching multiple targets and repeated occurrences. Practical 20 groups related algorithms under one prescribed practical rather than adding new practical numbers.

## Verification and limitations

Run `python tests/verify.py` from the repository root to execute every standalone example against its saved output and verify the Python tracing implementation with native CPython. Run `node tests/verify-simulations.js` to validate default simulator inputs. Run `node --check assets/app.js` (and similarly for other JS files) for syntax validation. Full browser/Pyodide end-to-end testing must be performed after deployment: browser navigation was restricted in the development environment and CDN execution could not be verified there.

## References

- Kadi Sarva Vishwavidyalaya, Faculty of Engineering & Technology, Python Programming syllabus, list of experiments, page 4 (2019–20 curriculum).
- [Python 3 tutorial](https://docs.python.org/3/tutorial/)
- [Python standard library](https://docs.python.org/3/library/)
- [Pyodide documentation (0.27.6)](https://pyodide.org/en/0.27.6/usage/quickstart.html)
- [Companion Soft Computing Virtual Lab](https://sunnymac.github.io/soft-computing-virtual-lab/)
