# How changes get made

Every change follows the same five steps, whether you make it or your AI coding tool does.

1. **Branch.** Start a new branch for each change. Don't work directly on `main`.
   *Why: your work in progress stays separate from the working app.*
2. **Pull request.** When the change is ready, open a pull request and fill in the short
   form. *Why: it tells the reviewer what changed and how you tested it.*
3. **Checks.** Automatic checks run on every pull request. They look for bugs, security
   problems and leaked passwords. If one fails, read its message, fix the problem and push
   again. *Why: a machine catches these faster and more reliably than a person.*
4. **Review.** Medal looks at the change and either approves it or asks for adjustments.
   *Why: a person judges what the checks can't, such as whether the change makes sense.*
5. **Merge.** Once the checks pass and the change is approved, it is merged.

## Good habits

- **Keep changes small.** One change per pull request is easier to review and to undo.
- **Never put passwords or keys in the code.** Ask us where they belong.
- **Don't switch off a failing check.** Fix what it found, or ask for help.
- **Stuck?** Open an issue in your project and describe what you were trying to do.
