[한국어](README.md)

# SaveCarrie

**A Claude Code plugin that turns a job posting into an HTML report: a breakdown of the posting, company research, and (if you share your resume) how well you fit.**

👉 **[Open the sample report](https://karolline.github.io/save-carrie/examples/2026-11-20-ACME-%ED%91%B8%EB%93%9C%ED%85%8C%ED%81%AC-%EB%B0%B1%EC%97%94%EB%93%9C-%EA%B0%9C%EB%B0%9C%EC%9E%90.html)** · [Open the sample list](https://karolline.github.io/save-carrie/examples/): made for a fictional company. Click through the tabs and sort the list in your browser. The sample is in Korean.

![Report](docs/images/report.png)

![List of reports](docs/images/index.png)

## What it does

- Splits the posting into requirements and explains them in plain words. Flags good signs and watch-outs about the work environment.
- Researches the company on the web: business, where the money is going, competitors, user reactions. **Every fact has a source link.**
- With your resume, it rates each requirement as met / partial / none, quoting your own resume lines, then gives a fit level (high/medium/low), selling points, and likely interview questions. A resume is optional.
- The result is **one HTML file** that opens offline and looks the same when emailed. Every analysis is collected on an index page.

It never invents experience or numbers. No evidence means "none"; no source found means "No data found".

## Install (2 minutes)

You need a paid Claude plan and [Claude Code](https://code.claude.com/docs/en/overview) (desktop app or terminal).

Type these two lines in Claude Code, one after the other:

```
/plugin marketplace add Karolline/save-carrie
/plugin install save-carrie@save-carrie
```

## Use

Open Claude Code in a folder where you want to keep the reports and say:

```
Analyze this job posting
(paste the posting text, attach a screenshot or PDF, or give a URL)
```

- On first use it asks for the report language (Korean/English) and the path to your resume (PDF, txt, md, image; skippable) once, and saves them in `save-carrie/settings.md`. Say "change save-carrie settings" to redo it.
- Reports are saved in `save-carrie/reports/` and opened in your browser. The index is `save-carrie/index.html`.
- Pasted text is the most reliable input. If you give several, the order of trust is pasted text, then image/PDF, then URL. Login-only or JavaScript-heavy job sites may fail as URLs; the plugin then stops and asks for pasted text instead of guessing.
- Or call it directly: `/save-carrie:analyze-job`.

## What's in the report

The top always shows the company, role and deadline, followed (with a résumé) by a **fit summary**: a fit badge (high/medium/low), a one-line conclusion, donut charts of met / partial / none counts for responsibilities, required and preferred qualifications, a "Gaps" box and a "To confirm" box. Below it are four tabs.

- **Fit assessment**: eligibility, numbered requirements (posting sentence + resume quote + verdict), work environment signals
- **Company research**: basics, where the money is going, versus competitors, what users say, where the company is heading (every fact sourced)
- **Interview prep**: selling points, likely questions (click to see how to answer), questions to ask
- **Original posting**

Without a resume there is no badge, charts, gaps, eligibility or verdicts, and the first tab is "Posting analysis". Printing opens all four tabs.

## Privacy

Reports and settings stay on your PC. The posting and your resume are sent to Claude (Anthropic) for analysis, and the company name is used for web searches.

## FAQ

**No resume?** Works. You get the breakdown, work environment signals, company research and questions to ask. The fit assessment needs a resume.

**Cost?** The plugin is free (MIT). Analysis uses your own Claude usage.

**Word (.docx) resume?** It may not be readable. Save it as PDF.

## Star, contribute, license

A star helps a lot. Issues and PRs welcome (see [AGENTS.md](AGENTS.md), in Korean). [MIT](LICENSE).
