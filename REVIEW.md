# Code Review: `Abdul001-ai/Abdul001-ai`

**Branch:** `claude/nice-pasteur-7olkxp` · **Date:** 2026-12-02 · **Reviewer:** Claude (autonomous, overnight)

## Scope: what the repo actually is

This is a **GitHub profile repository**. Its only file is `README.md`, about 7 KB of Markdown and inline HTML that GitHub shows on the profile page. That means:

- There is **no application code**, so there is no logic, error handling or runtime performance to review.
- There are **no tests, no linter config, no build** and no CI. I had nothing to run for step 4. Instead I ran an HTML tag-balance check on the README, and it passes.
- "Security" here means: no secrets or private data in the file, no untrusted scripts (GitHub strips them anyway), and links that send visitors where you intend.

The review covers structure, correctness of links and assets, accessibility, the third-party services the README depends on, and repo hygiene. Line numbers refer to `README.md` **before** my fix commit (`aacce19`).

## Findings

| # | Sev | Location | Issue | Status |
|---|-----|----------|-------|--------|
| 1 | **High** | `README.md:10`, `:137` | LinkedIn links point to the template placeholder `https://www.linkedin.com/in/your-profile`. That page is either missing or belongs to a stranger, so both LinkedIn buttons are broken or misleading. | **Needs your decision**: I don't know your real LinkedIn URL. |
| 2 | **High** | `README.md:60-107` | All four "Featured Projects" are template placeholders ("Project One"… with "One-line summary of…" text). Every "View Repo →" link goes to the profile root, not to a project. Visitors see an unfinished profile. | **Needs your decision**: needs real project names, descriptions and repo links. |
| 3 | Medium | `README.md` (whole file) | Your personal website `abdulraufkhan.com` was added in `fd8eb0d` ("Add personal website to README"). It was later dropped, by `2fad51e` or the `aacce19` redesign, and appears nowhere now. | **Needs your decision**: I didn't re-add it because the removal may have been on purpose. |
| 4 | Medium | `README.md:34` | Hidden `<img width="0">` loads `raw.githubusercontent.com/Platane/snk/output/giphy.gif`. That's another user's repo, and the URL returns **404** (I checked). It's leftover template code: invisible and broken, and it adds a failed request on every page view. | **Fixed**: removed. |
| 5 | Medium | `README.md:114-115` | Stats cards use the shared public `github-readme-stats.vercel.app` instance. It is often rate-limited or down, and the cards then show as broken images. | Skipped: works most of the time. Fixing it means self-hosting the service on Vercel, which is your call. See decisions. |
| 6 | Low | `README.md` (all 28 `<img>` tags) | No image had `alt` text. Screen readers got nothing, and a failed external image left a blank gap with no label. | **Fixed**: added descriptive `alt` to every image. |
| 7 | Low | `README.md:122-124` | Empty `<p align="center">` block that renders as stray vertical space. Probably where something used to be. | **Fixed**: removed. |
| 8 | Low | `README.md:16,40,58,109,130` | The section-divider GIF is hotlinked from another user's `user-images.githubusercontent.com` upload, five times. If they delete it, every divider breaks at once. | Skipped: works today. Optional: upload a copy to your own repo, such as `assets/divider.gif`. |
| 9 | Low | `README.md:51` | The `logo=openai` badge: OpenAI's icon was removed from Simple Icons, which shields.io uses, so the badge may render without a logo. I couldn't confirm this because the sandbox blocks shields.io. | Skipped: cosmetic and unverified. Check the live profile. |
| 10 | Low | `README.md:29` vs. Tech Arsenal | "Currently diving into MLOps & RAG" isn't backed by any badge or project. | Skipped: content and taste, not a defect. |
| 11 | Low | repo root | No link-check CI, so dead links (like #4) go unnoticed. | Skipped: adding CI is new infrastructure, beyond "small focused fixes". See decisions. |

**Security:** nothing found. There are no secrets, tokens or API keys in the file or its git history. All embedded services are read-only image endpoints keyed only on your public username. The README has no scripts.

## What I fixed

One commit, `e91b192`: *Fix README: remove dead snake image and empty block, add image alt text*

- #4: removed the hidden, 404ing Platane/snk image.
- #6: added `alt` text to all 27 remaining images.
- #7: removed the empty paragraph.

**Visible rendering is unchanged** apart from the gap from #7 going away. I verified that every `<img>` now has `alt` and that the HTML tags are balanced. I couldn't render-check against the live third-party image services because the sandbox's network blocks them. Please look at the profile page once after merging.

## What I skipped, and why

- **#1, #2, #3:** they need your real content (LinkedIn URL, projects, website). Guessing would publish wrong information on your public profile.
- **#5, #8, #11:** working today. Each fix adds hosting or CI that you should opt into.
- **#9, #10:** cosmetic or content preference, and #9 is unverified.
- **Tests/lint/build:** none exist and the repo has no code to test. I didn't add a test framework to a single-README repo.

## Decide in the morning

1. **LinkedIn URL (#1):** give me your real profile URL, or say to remove both LinkedIn buttons. This is the most visible problem.
2. **Featured projects (#2):** fill in 2–4 real repos, or remove the section until you have them.
3. **Website (#3):** should `abdulraufkhan.com` go back on the profile, for example as a badge next to LinkedIn?
4. **Optional hardening:** self-host `github-readme-stats` (#5), copy the divider GIF into the repo (#8), and/or add a weekly link-check GitHub Action such as `lychee` (#11).
5. **Merging:** nothing has been pushed to `main` or merged. The changes are on `claude/nice-pasteur-7olkxp`. Review them and merge when you're happy.
