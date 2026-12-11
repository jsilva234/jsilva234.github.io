---
title: Interview process
topic: System design
subtopic: Interview process
order: 1
---



# 4 steps for effective system design interview

## Step 1 - Undestand the problem and establish design scope
- Initiate with questions, even you are pretty sure
- Make sure there's an agreement between you and Interviewer of the scope of the problem
- Make assumption but confirm if they are good or need adjustment
- Right down the assumption. You may need then later
- Examples of question:
    - What features?
    - Platforms? (AI, Mobile, web?)
    - How many users?
    - Scaled unticipated, and in how much time?
    - Tech stack?
    - Existing services tha can be leveraged? (aws, s3, etc)

## Step 2 - Propose a high level design and get buy-in
- Develop a high level design plan
- Draw the key components (TODO: find app if interviewer dont provide)
- Do back-of-the-envelope calculation to confirm expected scale
- Think outloud
- Explain the high level design with use cases
- Explore how detailed should the design be
- Question the interviewer if its aligned with the expectations
- Clarification of overall goals and feature scope

## Step 3 - Design deep dive
- Align with the interviewer what is most important and deepen on it
- Try to understand the more important flow and deep on then (?)
- Avoid unecessary converstations that do not demonstrate your ability

# Step 4 - Wrap up
- Interviewer suggests a follow up or asks about something you want to detail
- Some suggestions:
    - Oportunity to show critial thinking. No system is ever perfect
    - Recap, specially if you gave multiple solutions
    - Error cases
    - Operatin issues: How to monitor metrics and errors; How to roll out the system 
    - How to handle the next scale curve
    - Other refinements