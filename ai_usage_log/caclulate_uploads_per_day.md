# AI Usage Log Entry

## Question

how to calculate nuber of proposed uploads a day for a video upload service

## Source

Google search ai overview

## Time accessed

Thursday December 3, 8:24 am

## Answer

To estimate the number of daily uploads for a video upload service (a standard system design and capacity planning problem), calculate Daily Active Uploaders (DAU_upload) multiplied by the average number of videos uploaded per creator per day.

1. Core Formula

\(\text{Daily\ Uploads}=\text{Daily\ Active\ Users\ (DAU)}\times \text{Creator\ Percentage}\times \text{Average\ Uploads\ per\ Creator\ per\ Day}\)

2. Step-by-Step Calculation Method

• Estimate Total Daily Active Users (DAU). Start with your target user base or Monthly Active Users (MAU) and apply a DAU/MAU stickiness ratio (typically 20%–50% for social/video platforms).
• Apply the Creator Ratio. Most users only watch content. Following the "1% rule" of internet culture, roughly 1% to 5% of daily active users actively upload videos on a given day.
• Segment by Creator Type. Because upload frequency varies drastically, split your active uploaders into tiers rather than using a single blanket average:
• Casual / Occasional Users (e.g., 80% of uploaders). Upload 1 video per day they are active (or a few per year).
• Regular Creators (e.g., 15% of uploaders). Upload 1–2 videos per day.
• Power Users / Media Brands (e.g., 5% of uploaders). Upload 5–20+ videos per day.
• Factor in Peak Traffic. Average daily uploads give you baseline storage needs, but your upload servers must handle peak concurrency. Multiply your average per-second upload rate by 2x to 5x to account for peak hours, weekends, or viral events.
