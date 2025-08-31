---
description: Generate session summary, document changes, and update implementation plan
argument-hint: [session_name] (optional, defaults to 'session')
---

Generate a comprehensive session summary for the current work session. This command will:
1. Analyze unstaged changes in the current git branch
2. Create a timestamped session summary in docs/sessions/
3. Update the implementation plan with completed tasks

Process:
1. First, get the current timestamp and unstaged changes:
   !git status --short
   !git diff --stat
   !date +"%Y%m%d_%H%M%S"

2. Analyze what was changed and built during this session by examining:
   - Modified files and their purpose
   - New features or fixes implemented
   - Tasks completed from the implementation plan
   
3. Create a session summary document at:
   `docs/sessions/${ARGUMENTS:-session}_$(date +%Y%m%d_%H%M%S).md`
   
   The summary should follow this format:
   - Session metadata (date, time, duration estimate, engineers)
   - Session overview (brief description)
   - What We Built (detailed list of changes)
   - Code Changes (files modified with purpose)
   - Tasks Completed (reference to implementation plan)
   - Known Issues or Limitations

4. Update `docs/planning/implementation-plan.md`:
   - Mark completed tasks as [x] 
   - Add any new tasks that were completed but not originally listed
   - Update completion status indicators (✅/⚠️/❌)
   - DO NOT add "Next Steps" or future plans - strictly document what was done

5. Provide a brief summary to the user of what was documented

Use the existing session file at docs/sessions/implementation_20250826_144742.md as a format reference.