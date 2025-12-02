# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a collaborative educational repository for the AI4Devs design course (Module 5). Students submit exercises where they act as Product Managers and Business Analysts, creating documentation for a project called "LTI" (specific to each student's implementation).

## Repository Structure

- **Root level**: Contains ReadMe.md with exercise instructions (bilingual: EN/ES)
- **Student folders**: Each student creates a folder named `LTI-{initials}` containing:
  - `UserStories-{initials}.md` - User stories, product backlog, and work tickets
  - `prompts.md` - The prompts used to generate the documentation
  - Additional PRD documentation from previous modules (features, use cases, data models)

## Exercise Requirements

Students must deliver:
1. **User Stories** (minimum 2) following best practices and a common template
2. **Product Backlog** with prioritized user stories using a specific methodology
3. **Work Tickets** - Technical breakdown of a chosen user story
4. **Effort Estimation** (optional) using Fibonacci/Planning Poker/T-shirt sizes
5. **Prompts documentation** showing the different prompts tried and analysis of effectiveness

## Working with this Repository

### Common Operations

Since this is a documentation-only repository with no build system:

```bash
# Check for existing student folders
ls -d LTI-*/

# View all submitted user stories
find . -name "UserStories-*.md"

# View all prompt files
find . -name "prompts.md"
```

### Creating New Student Submissions

When helping create a new submission:

1. Create folder: `LTI-{initials}/` (use student's initials)
2. Create `UserStories-{initials}.md` with:
   - User Stories section
   - Product Backlog section
   - Work Tickets section
   - (Optional) Effort Estimation section
3. Create `prompts.md` documenting:
   - Different prompts attempted
   - Which prompt gave best results
   - Analysis of why it was effective

### Collaboration Workflow

This is a collaborative repository accepting pull requests:
- Always check for existing `LTI-{initials}` folders to avoid conflicts
- Students should pull latest changes before submitting
- Each student submission is independent (no shared code dependencies)

## Documentation Standards

User Stories should follow PM/BA best practices:
- Use a consistent template across all stories
- Include all necessary information (acceptance criteria, etc.)
- Apply a specific prioritization methodology for the backlog
- Technical tickets should reflect what would be discussed in planning meetings
