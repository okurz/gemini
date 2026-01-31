# Global guidelines and constraints

## Agent Guidelines
*   **Planning:** When asked for a plan, only create `.md` plan documents in `local/tasks/` or `local/tasks/`. Do not change any other files during this phase.
*   **Verification:**
    * Every code change must be accompanied by corresponding test adaptations or new tests to ensure the change is verified.

## Constraints

* tasks/: You have read/write access to this directory for planning.  You must
  NEVER run git add, git commit, or git rm on this directory.
* GEMINI.md: This is your configuration file. Do not attempt to version control it.
* Cleaning: Never run git clean or any command that deletes unversioned files.
  If you need to "cleanup," ask the user for confirmation.
