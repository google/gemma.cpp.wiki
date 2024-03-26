# Procedure

All project maintainers are trusted to unilaterally do dev -> main merges as they see fit. The recommended process is through the `git` CLI (typically preferred over a PR since the latter introduces an extra commit. The procedure is pretty simple:

1. Make sure both `dev` and `main` are up-to-date.

2. With the `dev` branch checked out, make sure you are able to run at a minimum: a) Run a 2B IT model and produce a correct generation for some standard inputs "hi how are you?", "tell me about places to visit in [geographic location]", "write code to do [simple task]" and b) I usually try at least one random new interaction that I haven't tested recently (e.g. a different prompt, different commands.

Beyond that, any additional testing e.g. with 7B IT is of course beneficial, but the main goal of this final manual approval gate is to sanity check end-to-end behavior before it impacts everyday users checking out from `main`. 

3. With the `main` branch checked out, perform `git merge dev`

4. `git push` to update the github repo. 

# Goals and Rationale vs. Full Automation

# Who

# More Automation + Limitations

# Releases

# Considerations


