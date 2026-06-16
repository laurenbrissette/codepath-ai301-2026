# Contribution [#1]: Empty weights for MCQ

**Contribution Number:** 1
**Student:** Lauren Brissette
**Issue:** https://github.com/TEAMMATES/teammates/issues/12547
**Status:** Phase I 

---

## Why I Chose This Issue

The tech stack is well suited to the experience that I have, as it is primarily built using Java, JavaScript, and TypeScript.  Although I have written a lot of Java in my coursework, and have worked as a Teaching Assistant for Java courses, I have not yet worked on a deployed app that uses it.  I am excited to explore a larger Java codebase and understand some of the tools and more use-case specific features that are unlocked in a web development context.
 
---

## Understanding the Issue

### Problem Description

[In your own words, what's broken or missing?]

### Expected Behavior

[What should happen?]

### Current Behavior

[What actually happens?]

### Affected Components

[Which parts of the codebase are involved?]

---

## Reproduction Process

### Environment Setup

[Notes on setting up your local development environment - challenges you faced, how you solved them]

Set up was very smooth for this project, mainly thanks to the well organized and updated developer setup docs: https://teammates.github.io/teammates/getting-started.html 

It was also helpful that I had many of the technologies and packages downloaded already, and familiarity with the setup commands and what they were doing.  Even without this background knowledge, I think the process would have been manageable.

### Steps to Reproduce

1. Click "Login" in the top righthand corner of the home page
2. Select "Instructor Login" from the triggered dropdown
3. Login using your instructor credentials
4. Navigate to the "Sessions" tab 
5. Navigate to an existing session using "Edit"
6. Scroll to the bottom of the page and press "Add a new question"
7. Select either "Multiple choice (single answer) question" 
8. Fill out the question description and two options
9. Check "Options are weighted"
10. Make one of the weights for an answer empty (not 0)
11. Press "Save Question" in the bottom
12. Observe a red pop up saying "The server encountered an error when processing your request"
13. Make both weights numeric (non blank) and observe the question is now able to save.

Note this behavior is observed for both "single answer" and "multiple answer" multiple choice questions.

### Reproduction Evidence

- **Commit showing reproduction:** [\[Link to commit in your fork\]](https://github.com/laurenbrissette/teammates/tree/fix-issue-12547) 

No changes needed for reproduction beyond developer setup and steps described above.

- **Screenshots/logs:** [If applicable]

<img width="1070" height="723" alt="Screenshot 2026-06-15 at 2 38 58 PM" src="https://github.com/user-attachments/assets/085af218-2d05-44e7-97e8-27921f2ee603" />


<img width="1066" height="691" alt="Screenshot 2026-06-15 at 2 36 40 PM" src="https://github.com/user-attachments/assets/6b9af89b-43c8-4e3f-bc18-f1a989ed8bcd" />

- **My findings:** 
Question weights may be "0" without error.  Question weights may not be empty. If any question weight is empty, the error is "The server encountered an error when processing your request". 

Not all questions are required to be weighted, but if a question is weighted it is enforced that all options have weights.

---

## Solution Approach

### Analysis

This is an intentional feature in the current implementation.  In part, this is because averages are calculated from weighted multiple choice questions.  However, there has been a consensus in discussions that there is a benefit to extending the functionality.

### Proposed Solution

[High-level description of your fix approach]

### Implementation Plan

Using UMPIRE framework (adapted): 

**Understand:** Allow weighted multiple choice (single and multi) to have options without weights.  Adjust average calculations to accommodate this 

**Match:** [\[Rubric Question Statistics: Handle empty weights\]](https://github.com/TEAMMATES/teammates/pull/12545)

**Plan:** [Step-by-step implementation plan]
1. [Modify file X to do Y]
2. [Add function Z]
3. [Update tests]

**Implement:** https://github.com/laurenbrissette/teammates 

**Review:** [Self-review checklist - does it follow the project's contribution guidelines?]

**Evaluate:** 
- Follow the reproduction steps above
- For all combinations of single/multi, existing/new, all weights/partial weights/no weights, confirm questions and surveys can be created and saved

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
