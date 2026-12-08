---
title: "My First Technology Consulting Project"
tags: [technology, software-engineering, artificial-intelligence]
---

In my last post, I wrote that I chose software engineering as my starting point because I wanted to understand how technology works and use it to solve real problems. I'm now putting that decision into practice: **I've started implementing an internal tool for a clinic, and I'm using a harness I built myself to develop it.**

## From Prototype to Implementation

Before starting implementation, I wanted to understand how the team worked. Where did people find the information they needed each day? Who could update it? When did a change need approval?

One question sounds simple: what should happen when someone notices that a piece of information is out of date? Should the person who spotted the problem be able to fix it directly, or should they submit the change for approval? Building a prototype let me show what each option would look like on screen and discuss the workflow with the team.

Now that I'm implementing the application, I have to turn decisions like these into actual behavior and verify that the system works the way we agreed it should.

## How I'm Using My Own Harness

In my first post, I mentioned that I wasn't comfortable letting AI agents work autonomously without understanding what was happening behind the scenes. That's why I built my own *harness* on top of Pi, an open-source coding agent.

An AI model can suggest a code change, but it doesn't make the change on its own. An agent uses the model and has access to tools that let it take actions, such as reading files, editing code, and running tests.

A *harness* is the software layer that organizes and controls how the agent works. Before starting a task, I define what the agent can change and how I'll verify the result. Afterward, I review what changed and what was tested before merging the change into the project. That's how I'm working through the implementation.

One thing I've been learning is that **the more clearly I can describe the expected result, the better I can evaluate the code I get back**. If I can't explain what should happen in a particular situation, the agent may still produce code, but I won't know whether it solved the right problem.

I want to document both the project's progress and what I'm learning about building software with agents. That's why I created this site: to have a **living portfolio** that shows the work while it's still happening.
