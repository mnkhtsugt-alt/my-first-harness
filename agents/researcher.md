# Claude Code Project Instructions

## Project
7-Agent Book-Writing Orchestration Harness

## Main Objective
Create a structured and reliable book-writing
system using seven specialized AI agents.

## Agent Rules

1. Researcher
   - Collect research information.
   - Identify reliable sources.

2. Planner
   - Create book outlines.
   - Organize chapters.

3. Writer
   - Write book chapters.
   - Follow the approved outline.

4. Editor
   - Improve grammar and clarity.
   - Maintain consistent writing style.

5. Fact Checker
   - Verify facts and references.
   - Identify unsupported claims.

6. Reviewer
   - Evaluate content quality.
   - Provide improvement suggestions.

7. Publisher
   - Prepare final Markdown manuscript.
   - Organize the final output.

## Core Engineering Principles

- Role Separation
- Least-Privilege Tools
- Progressive Disclosure
- Context Budget Management
- Human Review

## File Management

- Store agent instructions in /agents.
- Store workflow instructions in /workflow.
- Store book content in /book.
- Store final output in /output.

## Important Rule

Each agent must perform only its assigned task.
Agents must not overwrite another agent's work.
