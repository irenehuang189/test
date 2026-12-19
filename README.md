# LimeStash — Full-Stack Engineering Take-Home

Welcome! This starter repo provides a basic Express + SQLite backend and React frontend so you don't waste time on project scaffolding.

## Task - Build a Mini "Timed Collectible Auction" Module
  Build a small full-stack web application (using your preferred stack, e.g., React/Next.js + Node/Go/Python + PostgreSQL/SQLite) that allows collectors to view a graded collectible card and place live bids.

## Core Requirement
  1. Item & Auction View (Frontend):
    - Display a collectible item (e.g., PSA 10 Charizard Card), its condition/grade, seller info, current highest bid, bid history list, and a live countdown timer.
    - Provide a form to place a new bid (must exceed the current highest bid by a minimum increment, e.g., Rp 50.000).
    - Once the bid timer is 5 seconds left before the auction ends, the screen will enlarge/emphasize the remaining auction timer.
  2. Bidding Engine & Concurrency (Backend):
    - Create an API endpoint POST /api/auctions/:id/bids.
    - Critical Edge Case: Handle simultaneous bids safely. If two users submit Rp 1.000.000 at the exact same time, only one must succeed, and the other must receive a clear conflict error.
    - Auto-Extension Rule: If a valid bid is placed within the last 30 seconds of the auction, automatically extend the auction end time by 30 seconds.
  3. Gamification Hook:
    Award the bidder +10 XP upon a successful bid, without blocking or failing the bid transaction if the XP update encounters an issue.

## Quick Start

1. **Install dependencies:**
   ```bash
   npm install && cd client && npm install && cd ..
   ```
2. **Seed the database & start both servers:**
   ```bash
   npm run seed
   npm run dev
   ```
   - Backend runs on: `http://localhost:4000`
   - Frontend runs on: `http://localhost:5173`

## Deliverables
GitHub repository or a zip file sent via email, with a clear README.md. If you use a Github repository, please make the Github repository a public repository prior to the Engineering interview.
- Setup intructions
- Schema decisions
- Concurrency strategy
- Potential improvement made due to the time limit
- If there is AI usage in the code: Please share one short, sanitized example of the instruction, the suggestion, what you accepted or changed, and how you checked it independently. No full chat history is needed. 
Deliverables are expected to be sent back within 48 hours from the time that we send the test. If the test is not able to be finished within the required time, please send the files and we will discuss them during the engineering interview.
