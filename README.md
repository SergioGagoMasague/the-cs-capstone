# The CS Capstone

*Planning, building and presenting a software project with a team and a partner.* A short open textbook for computer science students who build a real project in a team.

- Text and figures: [CC BY 4.0](LICENSE-TEXT.md)
- Templates and code: [MIT](LICENSE-CODE.md)

## Building the book

1. Install [Quarto](https://quarto.org/docs/get-started/) (1.5 or later). Typst, used for the PDF, ships with Quarto.
2. From this folder:

```bash
quarto preview            # live-reloading website while you write
quarto render             # website (_book/) and PDF
```

## Repository layout

```
_quarto.yml            book configuration (chapter order, formats)
index.qmd              preface
part1-starting/        writing, partners, teamwork, planning
part2-prd/             vision, requirements, screens, architecture, reviewing
part3-building/        design, Git and code review, building with AI, testing, putting it online
part4-presenting/      pitch, slides and demo, progress report
part5-finishing/       poster, repository, final report and video
appendices/            a complete example PRD, templates
images/                figures (SVG)
```

## Writing conventions

- One chapter takes about ten minutes to read. If you add something, look for something to remove.
- No course numbers, dates or grading. Those belong on the course site.
- ShelfCount, the food bank and the people in the examples are invented. Keep the numbers consistent between chapters.

## Publishing

`quarto publish gh-pages`
