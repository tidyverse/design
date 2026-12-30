A place to document (and hash out) development principles for packages in the [tidyverse](http://tidyverse.org).

A complement to <http://style.tidyverse.org>.

## Structure

Title should be a command.
Keep it as short as possible, and frame it positively (which you should do, not what you shouldn't do).

Sections:

-   What's the pattern?
    Brief description and why it's important.

-   What are some examples?
    Bulleted list of existing functions.
    Can be both positive and negative examples.
    Show results of code where useful.
    Goal is to include enough variety that everyone recognises at least one function, and can look up the docs for the details of the others.

-   What are the exceptions?

-   How to avoid/remediate/use it?
    Detailed explanation (with example) of how to prevent the problem, fix the problem, and/or use the pattern.

-   See also.
    Include related problems as bulleted list.

Case studies are useful for functions that need more explanation, have multiple problems, or need greater discussion of different trade-offs.

## Agent skills

Every chapter in the book is also available as an [Agent Skill](https://agentskills.io/),
so compatible coding agents can load the relevant design guidance when working on an
R package. Agent Skills is an open format; support and discovery locations vary by
tool. The generated skills are checked in under `skills/` as a portable source
collection. Each skill contains its chapter so it can be installed or reused on its
own.

GitHub Actions regenerates and commits changed skills when a chapter or `_quarto.yml`
changes on a pushed branch.

If you use the GitHub CLI, you can install all chapter skills with:

```sh
gh skill install tidyverse/design --all
```

Otherwise, you can copy skills from `skills/` into a skill directory supported by
your agent.

See the [`gh skill install` manual](https://cli.github.com/manual/gh_skill_install) for
options to install an individual chapter skill or choose a destination for a specific
agent.
