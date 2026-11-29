# Herbsaint Camp d'Entraînement

A gamified training app for new front-of-house hires at Herbsaint. It turns the server training manual into short, Duolingo-style lessons that staff can work through on their phones.

**Live app:** [www.herbsaint.training](https://www.herbsaint.training)

---

## Why this exists

Herbsaint already recruits and vets candidates well, and its most experienced staff set a high standard for professionalism and attention to detail. This app doesn't replace that. It **modernizes how that standard gets passed on** to new hires.

### The problem

- **Training is a significant investment per hire**, and there's no way to tell whether trainees have read the manual closely, or at all.
- **The manual teaches the menu, not how to sell it.** It covers enough to answer common guest questions, but puts little weight on selling and upselling.
- **There is no wine pairing module.**
- **Inexperience costs time on the floor.** Every time a manager or senior server corrects or covers for a new hire, that's time not spent selling, or on the small personal touches that set the service apart and bring guests back.

### The goal

**Fun, gamified learning → better-trained staff → better sales and guest experience.**

- **Meet trainees where they already are: on their phones.** The app borrows Duolingo's approach (gamification, active recall, spaced repetition) to keep engagement and retention up.
- **Build selling and upselling into the training** instead of stopping at menu knowledge.
- **Make training exciting**, especially for younger hires, through a playful interface, a mascot and animations.
- **Extend the value of training beyond the first weeks.** Ongoing modules, like the weekly wine education, help shorten the learning curve that normally only comes from time on the floor, so new staff get to selling and service sooner.
- **Give managers visibility** into who is actually doing the training.

---

## Features

### Lessons that follow the server training manual

Units and lessons follow the same sequence as the server tests. Each lesson is a series of questions.

https://github.com/user-attachments/assets/054872fc-68ae-4db7-bdd4-15f4cfc5cff1
<video src="public/gifs/tutorial-1.mp4" autoplay loop muted playsinline width="600"></video>








_Work through the lessons in order._
_Answer each question correctly to reach the end of the lesson._
https://github.com/user-attachments/assets/cec558a9-c538-4b53-8954-5ba3af438576

### Flash cards

Extra practice on menu items, organized by menu section (soups & salads, small plates, sides, and so on). Liking a card adds it to your **Saved** deck for focused review.

https://github.com/user-attachments/assets/5f1f0727-02c9-4153-8d7e-ea99b563d7c7


### Leaderboard

A leaderboard of the top 10 learners by XP.These could be tied to real rewards such as gift cards.

https://github.com/user-attachments/assets/10219a56-043a-4d4e-bf0e-cd14f70f37e5


### Bodega

A library of extra training documents and resources.

https://github.com/user-attachments/assets/c0a64fa3-7496-470a-853d-5e785c7a6516


### Also included

- **Wine Study:** a weekly wine education schedule with wine flash cards.
- **Tutorial walkthrough:** an onboarding carousel shown to new users.
- **What's New:** an in-app changelog.
- **Progress tracking:** an admin-only view of every user's course completion.
- **Admin dashboard** (`/admin`): manage courses, units, lessons, questions and answer options, built on [react-admin](https://marmelab.com/react-admin/).
- **Mascot, animations and confetti**, because training should be fun.

---

## Tech stack

| Area         | Tools                                                                                   |
| ------------ | --------------------------------------------------------------------------------------- |
| Framework    | [Next.js 16](https://nextjs.org) (App Router), React 19, React Compiler, TypeScript     |
| Styling / UI | Tailwind CSS v4, shadcn/ui, Base UI, Lucide icons, MUI (admin)                          |
| Auth         | [Clerk](https://clerk.com)                                                              |
| Database     | [Neon](https://neon.tech) serverless Postgres + [Drizzle ORM](https://orm.drizzle.team) |
| File storage | Vercel Blob (Bodega documents)                                                          |
| State        | Zustand                                                                                 |
| Admin        | react-admin + ra-data-simple-rest                                                       |
| Hosting      | [Vercel](https://vercel.com)                                                            |

---

## Getting started

### Prerequisites

- Node.js 20+
- A Neon (or other Postgres) database
- A Clerk application
- A Vercel Blob store (only needed for the Bodega page)

### 1. Install

```bash
git clone https://github.com/mjay88/herbsaint-camp-d-entrainement.git
cd herbsaint-camp-d-entrainement
npm install
```

### 2. Environment variables

Create a `.env` file in the project root:

```bash
# Database (Neon)
DATABASE_URL=
DATABASE_URL_UNPOOLED=

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=
NEXT_PUBLIC_CLERK_SIGN_UP_URL=
NEXT_PUBLIC_CLERK_SIGN_IN_FORCE_REDIRECT_URL=
NEXT_PUBLIC_CLERK_SIGN_UP_FORCE_REDIRECT_URL=

# Vercel Blob
BLOB_READ_WRITE_TOKEN=
BLOB_STORE_ID=
```

### 3. Set up the database

```bash
npx drizzle-kit migrate        # apply migrations in /migrations
npm run db:seed                # seed the course, units, lessons and questions
npm run db:seed-flashcards     # seed the menu flash cards
```

> ⚠️ `db:seed` **deletes** all existing course content and user progress before re-seeding. Don't run it against production unless that's what you intend.

### 4. Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Admin access

- The `/admin` dashboard is limited to the Clerk user IDs listed in [`lib/admin.ts`](lib/admin.ts).
- The user progress page requires `role: "admin"` in the user's Clerk **public metadata**.

---

## Scripts

| Command                          | Description                                                              |
| -------------------------------- | ------------------------------------------------------------------------ |
| `npm run dev`                    | Start the dev server                                                     |
| `npm run build`                  | Production build                                                         |
| `npm run start`                  | Serve the production build                                               |
| `npm run lint`                   | Run ESLint                                                               |
| `npm run db:seed`                | Reset and seed course content (destructive)                              |
| `npm run db:seed-flashcards`     | Seed menu flash cards                                                    |
| `npm run db:reset-user-progress` | Clear all user progress, question progress and saved cards (destructive) |

---

## Project structure

```
app/
  (marketing)/      Landing page
  (main)/           Signed-in app: learn, flash-cards, wine-study, leaderboard,
                    quests, bodega, updates, user-progress, courses
  lesson/           Lesson / question flow
  admin/            react-admin dashboard
  api/              REST endpoints used by the admin dashboard
  onboarding/       First sign-in setup
actions/            Server actions (progress, saved cards, onboarding)
components/         Shared UI, modals, shadcn/ui components
db/                 Drizzle schema, relations, queries
migrations/         Drizzle migrations
scripts/            Seed and reset scripts
store/              Zustand stores for modals
public/             Mascot, menu drawings, audio, tutorial videos
```

---

## Roadmap / backlog

**In progress / up next**

- [ ] Update the tutorial modal videos for mobile
- [ ] Improve admin functionality and UI (may require reworking the curriculum data model)
- [ ] Add a way to remove a card while viewing the Saved deck
- [ ] Link the `reset-userProgress.ts` script to deleting users in Clerk
- [ ] Add a **Review** step right after each lesson that revisits missed questions
- [ ] Testing: unit, end-to-end and beyond
- [ ] Resolve all outstanding `TODO` comments in the codebase, especially removing artifacts from original app, ie all references to Hearts, Updates, Quests

**Planned features**

- [ ] Streak counter
- [ ] Glossary of culinary terms
- [ ] Spaced-repetition scheduling for review
- [ ] Push notifications to encourage daily practice
- [ ] Selling / upselling and wine pairing modules
- [ ] Deeper integration with weekly wine education

---

## Deployment

Hosted on **Vercel** and deployed at **[www.herbsaint.training](https://www.herbsaint.training)**. Set the environment variables above in the Vercel project settings.
