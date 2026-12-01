# Conjugation Practice — ボボの冒険

A visual-novel-style web game that teaches Japanese **transitive and intransitive verb conjugation**. Players guide a stick-figure character named **Bobo** through short illustrated stories, conjugating verbs in polite form (～ます / ～ました) to advance the plot.

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [How to Play](#how-to-play)
- [Content Structure](#content-structure)
  - [Frame Triplets](#frame-triplets)
  - [Story Layout](#story-layout)
  - [Adding a New Story](#adding-a-new-story)
- [Credits](#credits)
- [Contributing](#contributing)
- [License](#license)

## Overview

The game follows **Bobo** (ぼぼ), a stick-figure student at 棒人間高校, through three self-contained stories. Each story presents five conjugation challenges built around transitive/intransitive verb pairs. The conjugation forms practiced are:

- **～ます** — present tense polite
- **～ました** — past tense polite

Stories currently included:

| # | Title | Verbs Practiced |
|---|-------|-----------------|
| 1 | Bobo's Day at School | おとす・おちる・あける・わく・わかす |
| 2 | Bobo Plays a Video Game | つける・たすける・あがる・きこえる・けす |
| 3 | Bobo Does a Relay Race | かえる・うごかす・はじまる・うごく・あつめる |

Players select a story from the home page, answer conjugation prompts in hiragana or kanji, and receive immediate narrative feedback. Completed stories are marked with a green ✓ badge on the home page, with progress persisted in `localStorage`.

## Tech Stack

| Tool | Version |
|------|---------|
| [Next.js](https://nextjs.org/) | 15.0.7 |
| [React](https://react.dev/) | 18.3.1 |
| [Mantine](https://mantine.dev/) | 7.13.4 |
| [TypeScript](https://www.typescriptlang.org/) | 5.5.2 |
| [Yarn](https://yarnpkg.com/) (Berry) | 4.5.1 |
| PostCSS | ^8.4.38 |
| ESLint | 8.57.0 |

The app uses the Next.js App Router with Mantine's dark color scheme enabled by default.

## Project Structure

```
conjugation-practice/
├── app/
│   ├── layout.tsx            # Root layout — MantineProvider, dark theme, metadata
│   ├── page.tsx              # Home page — story list, player name modal, How to Play, Credits
│   ├── story/
│   │   └── page.tsx          # Story game engine — frame navigation, scoring, answer checking
│   └── components/
│       └── Frame.tsx         # Frame interface & frameList — all story content lives here
├── public/
│   └── frames/               # Story frame images (frame-{story}-{index}.jpg)
├── theme.ts                  # Mantine theme overrides (currently empty)
├── next.config.mjs           # Next.js config (strict mode, SWC minify, Mantine optimizations)
├── postcss.config.cjs        # PostCSS with Mantine preset & breakpoint variables
├── tsconfig.json             # TypeScript configuration
├── .yarnrc.yml               # Yarn 4 config (node-modules linker)
└── package.json              # Dependencies & scripts
```

## Getting Started

**Prerequisites:** Node.js (v18+) and Yarn.

```sh
# Clone the repository
git clone https://github.com/Brown-University-Library/conjugation-practice.git
cd conjugation-practice

# Install dependencies
yarn install

# Start the development server
yarn dev
```

Other available scripts:

```sh
yarn build   # Production build
yarn start   # Serve production build
yarn lint    # Run ESLint
```

## How to Play

1. **Enter your name** — on first visit a modal asks for your name, which is saved in `localStorage` and displayed as a greeting on return visits.
2. **Pick a story** — the home page shows three story cards. Click one to begin.
3. **Conjugate verbs** — each challenge shows a scene, a dialogue prompt (e.g. `スマホを ____`), and a text input. Type the correct conjugation in **hiragana or kanji** and click **Submit**.
4. **Feedback** — a correct answer shows a positive outcome scene and a **Next** button. An incorrect answer shows a negative outcome and a **Try Again** button.
5. **Three attempts** — you have 3 tries per question. After 3 failures the correct answer is revealed; you must then type it to proceed.
6. **Scoring** — points are awarded per question: **1000** (1st try), **500** (2nd), **100** (3rd), **0** (answer revealed).
7. **Completion** — finishing all five questions in a story adds a green **✓** badge to that story's card on the home page (persisted across sessions).
8. **Home button** — returns to the story list at any time, but progress within the current story is lost.

## Content Structure

All story content is defined in [`app/components/Frame.tsx`](app/components/Frame.tsx) as the exported `frameList` array.

### Frame Triplets

Each conjugation challenge is a block of **three consecutive frames**:

| Offset | `type` | Purpose |
|--------|--------|---------|
| 0 | `question` | Shows the scene, dialogue prompt, and text input. Has `hiragana_answer`, `kanji_answer`, and `prompt` fields. |
| 1 | `wrong` | Displayed when the player answers incorrectly. |
| 2 | `right` | Displayed when the player answers correctly. |

### Story Layout

Each story occupies a fixed block of **15 frames** (5 questions × 3 frames each):

- Story 1: frames 0–14
- Story 2: frames 15–29
- Story 3: frames 30–44

The story engine uses `frame % 15 === 14` to detect that a story has been completed, and `frame % 3` to determine the current frame's role within a triplet.

### Adding a New Story

To add a fourth story:

1. **Create frame images** — add `.jpg` files to `public/frames/` following the naming convention `frame-4-{index}.jpg`.
2. **Append 15 frames** to `frameList` in [`Frame.tsx`](app/components/Frame.tsx) — 5 question/wrong/right triplets starting at index 45.
3. **Register the story** in the `stories` array in [`app/page.tsx`](app/page.tsx):
   ```ts
   { frame: 45, title: "Your Story Title", image: "frames/frame-4-5.jpg" }
   ```

## Credits

- **Project Director & Japanese Language Content**: Atsuko Suga Borgmann
- **Game Design & Programming**: Angel Arrazola and Ross Williams
- *This project was developed at Brown University with support from the UTRA.*
- *Art for "Bobo" sourced from AC Illustration author [ちょこぴよ](https://www.ac-illust.com/main/profile.php?id=aGKSuoSZ&area=1)*

## Contributing

Contributions are welcome. Please open an issue or pull request on the [GitHub repository](https://github.com/Brown-University-Library/conjugation-practice).

## License

No license file is currently included in this repository. Contact the project maintainers for usage terms.
