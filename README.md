# AI Meeting-to-Tasks Workflow
----------------------------------------
## 1. PROBLEM STATEMENT:
In many team meetings, important action items are discussed but not clearly documented. Converting meeting notes into structured tasks with priorities and owners is often done manually and can take significant time. This process may also lead to missed tasks or unclear responsibilities.

## 2. CURRENT STATE:
Currently, after each team meeting, the meeting notes are reviewed manually. Tasks are extracted from the notes and rewritten in a separate list. This usually takes 20–30 minutes per meeting, and sometimes tasks or deadlines may be missed.

## 3. TRIGGER:
The workflow starts when meeting notes are available after a team meeting.

For example:

* Weekly team meeting

* Project sync meeting

* Sprint planning meeting

## 4. INPUT DATA:
```
Project: Rihal Website v2 – Weekly Engineering Sync
Date: March 12

Discussion Points:

• The CareersHero section still has responsive issues on mobile screens.
• Zahra will fix the layout problem and test on different breakpoints.
• Ahmed needs to review the Footer component pull request before merging.
• Arabic translations for the homepage are still incomplete.
• The navigation menu is not working correctly on small devices.
• A login page error was reported by multiple users.
• The team needs to prepare a demo for the upcoming stakeholder meeting on Friday.
• The design team will provide updated icons for the navigation bar.

````
Source of data:
Meeting notes from the project discussion.

## 5. AI PROMPT TEMPLATE:

```
You are an AI project coordination assistant for a software development team.

Context:
The following text contains meeting notes from a project meeting.

Task:
Analyze the meeting notes and extract all actionable tasks.

Requirements:
1. Identify clear action items.
2. Assign a priority level (High / Medium / Low).
3. Suggest a possible owner if mentioned.
4. Identify any blockers or dependencies.

Output Format:

Task | Priority | Suggested Owner | Deadline | Notes

Meeting Notes:
[MEETING_NOTES]
```
## 6. OUTPUT:

After running the workflow, the AI generates:

* A structured task table

* Suggested owners

* Priority levels

* Notes or dependencies

Audience:
Software development team and project lead.

The output can be shared with the team as a meeting task summary.

## 7. AUTOMATION TOOL: 

Automation tool used:

ChatGPT (Manual AI Workflow)

Steps:

1. Copy meeting notes

2. Paste them into the AI prompt

3.  Run the prompt

4. Review the generated task list 



## 8. REVIEW STEP:
The meeting organizer or team lead reviews the generated tasks.

Review time:
3–5 minutes

They verify:

* task accuracy

* priority levels

* responsible person

After verification, the task list is shared with the team.

## 9. TIME SAVED:
Before automation:

≈ 25 minutes per meeting

After using AI:

≈ 5 minutes

Estimated time saved:

≈ 20 minutes per meeting

For three meetings per week, the workflow saves about one hour weekly.

----------------------------------------------------------------------
1️⃣1️⃣ RESPONSIBLE AI CHECK

To ensure responsible AI usage:

* No sensitive or confidential data is included in the prompt.

* Meeting notes can be anonymized if necessary.

* A human review step ensures accuracy before sharing the output.

1️⃣2️⃣ LIVE BUILD — Test Your Workflow
Example Input

Meeting notes from the Rihal Website engineering meeting:
```You are an AI project coordination assistant for a software development team.
Context: The following text contains meeting notes from a project meeting. 
Task: Analyze the meeting notes and extract all actionable tasks. 
Requirements: 1. Identify clear action items. 
2. Assign a priority level (High / Medium / Low).
3. Suggest a possible owner if mentioned. 
4. Identify any blockers or dependencies.
Output Format: Task | Priority | Suggested Owner | Deadline | Notes
Meeting Notes:
Project: Rihal Website v2 – Weekly Engineering Sync 
Date: March 12 
Discussion Points:
• The CareersHero section still has responsive issues on mobile screens.
• Zahra will fix the layout problem and test on different breakpoints.
• Ahmed needs to review the Footer component pull request before merging. 
• Arabic translations for the homepage are still incomplete. 
• The navigation menu is not working correctly on small devices.
• A login page error was reported by multiple users.
• The team needs to prepare a demo for the upcoming stakeholder meeting on Friday.
• The design team will provide updated icons for the navigation bar.
```

Example AI Output

| Task                                                               | Priority | Suggested Owner           | Deadline                | Notes                                            |
| ------------------------------------------------------------------ | -------- | ------------------------- | ----------------------- | ------------------------------------------------ |
| Fix responsive issues in the CareersHero section on mobile screens | High     | Zahra                     | ASAP                    | Needs testing across multiple breakpoints        |
| Test CareersHero layout on different screen sizes                  | High     | Zahra                     | ASAP                    | Ensure responsiveness for mobile and tablet      |
| Review the Footer component pull request before merging            | Medium   | Ahmed                     | Before next release     | Required before merging to main branch           |
| Complete Arabic translations for the homepage                      | Medium   | Localization Team         | Before stakeholder demo | Missing translations in Arabic version           |
| Fix navigation menu issue on small devices                         | High     | Frontend Team             | ASAP                    | Menu not functioning correctly on mobile screens |
| Investigate and fix login page error reported by users             | High     | Backend / Full-Stack Team | ASAP                    | Multiple user reports indicate a critical issue  |
| Prepare a demo for the stakeholder meeting                         | High     | Project Team              | Friday                  | Demo must showcase working features              |
| Provide updated navigation bar icons                               | Low      | Design Team               | Before UI update        | Dependency for final UI polish                   |


Blockers / Dependencies

* Footer PR merge depends on Ahmed's review.

* Navigation bar update depends on design team providing new icons.

* Stakeholder demo depends on:

* Fixing critical issues (login page + navigation menu).

* Completing homepage Arabic translations..