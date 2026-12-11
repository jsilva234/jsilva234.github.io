---
title: Glossary
topic: Programming
subtopic: AI
order: 1
---

### AI agent

A model that works in a loop toward a goal: it decides an action, calls a tool, reads the result, and decides the next action until it is done.  
The loop itself is run by an [AI harness](#ai-harness).

### AI harness

The code around the model that makes it an agent.  
It runs the loop, exposes the tools, feeds results back to the model, and manages what the model sees.  
The model only produces text, the harness is what acts on it.
