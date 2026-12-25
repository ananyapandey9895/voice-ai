# Kaam Bolta Hai (The Work Speaks)

**Developers have GitHub. Everyone else has kaam.**

Kaam Bolta Hai helps skilled workers turn a finished job into a customer-verified video and portfolio, just by speaking in their own language.

A project built as part of the **Sarvam AI Year-End Hackathon 2026**.

> **Status:** In development (December 25–30, 2026). This README describes the planned build. See [Progress](#progress) for what works today.

## Hackathon Details

- **Event:** Sarvam AI Year-End Hackathon 2026
- **Track:** Open Initiative
- **Project Name:** Kaam Bolta Hai
- **Team Name:** PartTimeHumans
- **Live Link:** [Coming soon]
- **Demo Video:** [Coming soon]

## Overview

An electrician finishes a job, takes before and after photos, and describes the work in Hindi for 20 seconds. The customer opens a link, hears the summary in Kannada, confirms it and leaves a short voice review.

Kaam Bolta Hai turns this into a 30-second video with photos, narration, subtitles and the customer's real voice. The worker can share it on WhatsApp and add it to a portfolio page that helps win the next job.

## Problem Statement

Electricians, tailors, mehendi artists and other skilled workers often do excellent work but have little to show new customers:

- **No proof of work:** photos stay in phone galleries, and praise is lost after the job.
- **Hard to present:** writing posts, editing videos and building websites takes time and skills many workers don't have.
- **Language gap:** a worker and customer may not share the same first language.
- **Low trust:** new customers can't easily tell whether a photo or review is genuine.

## Proposed Solution

1. **Speak:** the worker adds before and after photos and describes the job in their language.
2. **Ask:** the app asks one or two follow-up questions aloud, such as "How long did it take?"
3. **Confirm:** the customer opens a one-time link, hears the job summary in their language, and approves or corrects it.
4. **Vouch:** the customer leaves a 10-second voice review.
5. **Share:** the app creates a short video for WhatsApp and adds the job to the worker's portfolio.

**Our main rule:** no job gets a "verified" badge until the customer confirms it.

## Key Features

- **Voice-first job entry:** no typing or writing skills needed.
- **Smart follow-up questions:** the app asks for useful details the worker left out.
- **Customer verification:** customers confirm or correct the job through a link, without an account.
- **Real voice reviews:** new customers hear from the person who received the work.
- **Automatic video:** photos, narration, subtitles and the review become one short video.
- **Portfolio page:** each worker gets one link showing all their verified jobs.

### Hackathon Scope

We are building one complete flow: **one trade, two languages (Hindi and Kannada), customer verification, one video format and a portfolio page.**

Payments, a marketplace and a native mobile app are outside the hackathon scope.

## Technology Stack

| Layer | Planned technology |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS |
| Backend | Next.js API routes |
| Database and media storage | Supabase |
| AI and voice | Sarvam AI APIs |
| Video creation | FFmpeg |
| Sharing | WhatsApp share links |
| Hosting | To be decided |

## Sarvam AI Integration

| Sarvam product | Role in Kaam Bolta Hai |
|---|---|
| **Saaras** | Transcribes the worker's description, follow-up answers and customer review |
| **Sarvam 105B** | Extracts job details, chooses follow-up questions and writes the summary |
| **Mayura / Sarvam Translate** | Translates the summary, review and subtitles |
| **Bulbul** | Speaks the questions, customer summary and video narration |

## Project Architecture

```mermaid
flowchart TD
    A[Worker adds photos and a voice note] --> B[Saaras transcribes]
    B --> C[Sarvam 105B extracts job details]
    C --> D{Are important details missing?}
    D -- Yes --> E[Bulbul asks a follow-up question]
    E --> F[Worker answers by voice]
    F --> B
    D -- No --> G[Mayura translates the summary]
    G --> H[Customer opens a one-time link]
    H --> I[Bulbul reads the summary aloud]
    I --> J{Does the customer confirm?}
    J -- No, correct it --> K[Worker reviews the correction]
    K --> G
    J -- Yes --> L[Customer records a voice review]
    L --> M[FFmpeg creates the video]
    M --> N[WhatsApp sharing]
    M --> O[Verified portfolio page]
```

## Safety and Privacy

- **Consent first:** customers choose whether their voice, name and photos can be published.
- **Private by default:** addresses and phone numbers are not shown publicly.
- **Reducing fake reviews:** each review is tied to one job through a one-time link and the customer's phone number.
- **Honest reviews:** the customer's original recording is kept, and AI does not change its meaning.
- **Easy removal:** workers and customers can ask for their content to be removed.

## Installation and Setup

> These steps apply once the first version of the code is added.

### Prerequisites

- Node.js 20 or later
- FFmpeg
- A Sarvam AI API key
- A Supabase project

### Steps

1. Clone the repository:

   ```bash
   git clone [Repository URL]
   cd [Repository Folder]
   ```

2. Install the dependencies:

   ```bash
   npm install
   ```

3. Create a `.env.local` file:

   ```env
   SARVAM_API_KEY=your_sarvam_api_key
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

   Never commit this file or share your API keys.

4. Start the app:

   ```bash
   npm run dev
   ```

5. Open `http://localhost:3000`.

## Usage

**Worker**
1. Add before and after photos.
2. Describe the job by voice and answer the follow-up questions.
3. Send the confirmation link to the customer.
4. Share the finished video or portfolio link.

**Customer**
1. Open the link and listen to the job summary.
2. Confirm it or correct any mistakes.
3. Record a short review and choose what can be made public.

**New customer**
1. Open the worker's portfolio.
2. Watch verified jobs and listen to real customer reviews.

## Progress

- [ ] Photo upload and voice recording
- [ ] Transcription and job detail extraction
- [ ] Spoken follow-up questions
- [ ] Translated customer summary
- [ ] Customer confirmation and corrections
- [ ] Voice review and consent
- [ ] Video creation with subtitles
- [ ] WhatsApp sharing
- [ ] Portfolio page
- [ ] Live deployment
- [ ] Demo video

## Future Scope

- More trades and Indian languages
- Stronger customer identity checks
- Posting directly to social media
- Portfolios for home-service agencies and training institutes

## Team Members

This project was built through equal collaboration and contributions from all team members.

- Sridevi Prasanna Turaga
- Ananya Pandey
- Akarsh Jain

## Acknowledgements

Built as part of the Sarvam AI Year-End Hackathon 2026, using Sarvam AI's language and speech products.

