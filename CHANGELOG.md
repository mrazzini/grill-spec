# Changelog

## 0.1.3

- The setup is three short questions instead of six long steps. It decides what has an obvious answer,
  and puts the detail in the files.
- The interview draws. When a feature has a screen, you get a sketch in your product's own style that you
  can click, and the spec waits for your yes on it.
- Questions are capped at 80 words, in the interview too.
- The setup checks that competitor notes meant to stay out of git really are ignored.

## 0.1.2

- The setup works for consumer apps too. It used to reject a competitor without a help centre, which
  threw out the products people really use in crowded markets.
- It asks which products you already know, reads where users say what they use, and ranks by real use
  before overlap.
- It shows the whole list again after each change, and says what left it.

## 0.1.1

- Installs in Codex, OpenCode and Antigravity as well as Claude Code, and the README says how to
  start it in each.
- Benchmarks research several competitors at the same time. Before, the benchmark agent was asked to
  start the others, which it cannot do in Claude Code, and it did all the work alone.
- A benchmark accounts for every competitor it picked, and says when notes could not be opened.
- The setup says plainly to stop and wait after each question. A small model may still hurry.
- The setup asks for competitor notes you already have, also in another project.
- A search result's snippet no longer counts as a source.
- The setup leaves no drafts outside your project.

## 0.1.0

- First version: guided setup and spec interview.
