# CSOPESY Mock Finals Exam

A self-contained review tool for the CSOPESY (Operating Systems) finals, with a companion keyword sheet.

**Open it:** https://aq7zo.github.io/CSOPESY-finals-mock-exam/

## What's here

| File | What it is |
|---|---|
| [`CSOPESY-mock-finals-exam.html`](CSOPESY-mock-finals-exam.html) | The mock exam and practice quizzes. One HTML file that works offline. |
| [`CSOPESY-finals-keywords.docx`](CSOPESY-finals-keywords.docx) | A two-column Word sheet of key terms, sequences, formulas and look-alike pairs to memorize. |

## Coverage

Lectures 2 to 9:

1. Operating System Structure
2. I/O and Display Interfaces
3. Processes
4. Threads
5. CPU Scheduling
6. Synchronization Tools
7. Main Memory
8. Virtual Memory

The bank has 261 questions: 158 on concepts and terms and 103 problem-solving questions, all single answer, multi-select or True/False. Problem-solving questions come in problem sets (scheduling tables, paging and frame allocation, page replacement, semaphore traces, C++ class analysis), and each set's setup is shown above every one of its questions. The bank also includes the midterm exam's questions and the paging and frame-allocation exercises. Each mock exam draws 100 questions (66 concept, 34 problem solving), weighted by how much each lecture covers.

## How to use it

- **Mock exam:** 100 items across all topics, with each problem set's questions kept together. Answers are revealed only after you submit. You can reorder the sections, and after your first attempt the app recommends a weakest-first order. Mock exams are the only thing that sets your mastery per topic.
- **Practice by topic:** quizzes on one topic or subtopic with instant feedback, on concepts, problem solving or both. They put the concepts you missed in your latest mock exam first. Practice never changes your mastery.
- **Results:** score per topic, misconceptions (wrong while sure), lucky guesses, a study plan and a full answer review.
- **Citations:** every revealed answer links to the slide it comes from, with the supporting text highlighted.

Your progress is saved in your browser's local storage. It stays on that browser and device only. Use **Export progress** and **Import progress** on the home screen to back it up or move it.

## Keyword sheet

Download [`CSOPESY-finals-keywords.docx`](CSOPESY-finals-keywords.docx) and open it in Word. It follows the lecture order. Each lecture has key terms, then algorithms and step sequences, formulas, acronyms, and a **Don't Confuse** section of easily mixed-up pairs.

## Related reviewers

| Reviewer | Site | Repository |
|---|---|---|
| CPU Scheduling | https://aq7zo.github.io/csopesy-cpu-scheduling-reviewer/ | https://github.com/aq7zo/csopesy-cpu-scheduling-reviewer |
| Memory Management | https://aq7zo.github.io/csopesy-memory-management-reviewer/ | https://github.com/aq7zo/csopesy-memory-management-reviewer |
| Process Control Block | https://aq7zo.github.io/csopesy-process-control-block-reviewer/ | https://github.com/aq7zo/csopesy-process-control-block-reviewer |
| The OS Study Workbook (created by @IsTyrone)| https://istyrone.github.io/CSOPESY | https://github.com/IsTyrone/CSOPESY |

## Notes

- The lecture slides (`sources/`) are not in this repository because they are the instructor's material. The exam still shows the cited slide text in its built-in source viewer, but the **Open original file** links don't work on the published site.
- Questions come from the lecture slides, the midterm exam and the class's paging and frame-allocation exercises, and nothing else. Canvas didn't show the midterm's correct answers, so that answer key was worked out after the exam. If something looks wrong, check the cited source.

Built with [`Mock Exam Builder`](https://github.com/aq7zo/mock-exam-builder).
