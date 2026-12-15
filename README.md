Testing Ruleset With New Branch


Ruleset testing checks if branch protection is working before applying to main branch.

- Create a new branch named test-ruleset
- Make a small change in any file and commit it
- Try to push the branch to GitHub
- Check if GitHub blocks direct push or asks for Pull Request
- Create a Pull Request from test-ruleset to main
- Check if approval is required

If Pull Request is required, your ruleset is working successfully.
