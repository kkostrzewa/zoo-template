# New Zoo repo: finish setup

This repo was created from zoo-template. Before writing code:

1. Set `stacks:` in `.standards/zoo.yml`.
2. Run the `onboard` skill (`/zoo:onboard` in Claude Code). It seeds the README, PR template and CI, and
   syncs the managed standards. The skill lives in zoo-standards, not here;
   see [Onboarding a repo](https://github.com/kkostrzewa/zoo-standards#onboarding-a-repo)
   for the three ways to run it (Claude Code plugin, any AI agent, or by hand).
3. Replace `LICENSE` with your own, or delete it. It's the template's.
4. Delete this file. (Onboarding already replaced the template README.)
