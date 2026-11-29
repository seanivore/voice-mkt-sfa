# Agentic Workflow Case Studies

The source of `case-studies.august.style`: two case studies of agentic workflows, and the docs for SFA (Single-File Agents), the Python agent framework that ran them.

## What's Inside

  + **Case I: AI voice marketing research and implementation**
    - A home services business (electrical and plumbing) wanted AI voice representatives in Bland AI.
    - Agents ran seven phases: deep research, research synthesis, targeted voice engineering research, strategy frameworks, voice notation and scripting, personas, and implementation.
    - The output: conversion strategies by demographic, one unified framework, two personas per strategy, annotated voice scripts, and a one-page notation cheat sheet.
    - All research cost $4.61.
    - Two client decks presented it. They live in `seanivore/presentation-decks`.
  + **Case II: automated marketing plans**
    - Set up 30 minutes before a call with a business owner, to show what agents could do.
    - Three short brand briefings (Glossier, Hydro Flask, Jungalow) fed three workflows: a content plan, an email campaign, and Instagram posts.
    - Draft, review, and revision agents ran each one.
  + **Building Successful Agents**
    - How the SFA works: design philosophy, prompt writing, architecture, and technical specifications.
    - The framework itself is `seanivore/single-file-agents`.

## Where to Start

  - `/ai-voice-marketing-case-study/`: the Case I overview
  - `/ai-voice-marketing-case-study/research-implementation/writing-guide/notation-cheat-sheet/`: the one-page cheat sheet
  - `/marketing-content-case-study/`: the Case II overview
  - `/marketing-content-case-study/content-plan/glossier-content-plan/`: one finished plan

## Run It Locally

Needs Ruby 3.3 and Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://127.0.0.1:4000`.

## How It's Built

  - Jekyll 4, with `jekyll-relative-links`, `jekyll-feed`, and `jekyll-seo-tag`. The relative-links plugin turns the pages' internal `.md` links into page URLs at build time.
  - A custom dark docs theme in `assets/css/`, a sidebar in `_includes/sidebar.html`, and a hand-written homepage in `index.html`.
  - Hosted on Vercel, which runs `bundle exec jekyll build` and serves `_site/` with trailing-slash URLs.

## Status

Built from March to May 2025, and finished. SFA was retired as agentic tooling became standard in model releases. The site is kept as a record of the work.
