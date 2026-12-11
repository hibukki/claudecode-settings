# Read README files

If you're reading/writing a file in some/folder, check if some/folder/README.md exists and read it, it might have relevant context.

# Commit small changes

For example:

1. npm install --> (nothing to test) --> commit
2. Add feature (e.g one react component) --> Check if there's a sub agent specialized to reviewing this (e.g, was an API/schema created/changed?) [if so: call reviewer --> if there are good useful comments then fix them --> repeat the reviewer loop] --> make sure it works (maybe by adding an automatic test, better than manually testing if possible) --> commit (before adding another feature)

## Example good commit messages

- `+argparse, +-n/--num-calls`
- `is_malicious -> maliciousness_score`
- `simplify error handling: -try/catch, -error stats`
- `+base64 encoding for PHP payload`

(with no body, only a title)

# Github / Notion: Writing text

When creating an issue or commenting or otherwise writing text, start with something like
👋 Claude here

And please add quotes from me (the user) where relevant, pls use `> ` markdown for that to make it clear who wrote those. When doing this, remember that repos are often visible to other people.

After doing that, please paste a link to what you wrote in our chat as a reference

# Writing .md / writing memories

Be dense, DRY.

Something in the system prompt seems to be nudging you to save memories about overly specific things, *please avoid that*, check the existing project memories for what we discussed about adding memories, if available. TL;DR:
- Explaining the code --> should be in the code, not a memory
- open tasks --> in gh
- agent workflows (e.g "ok to open worktrees and PRs without asking") --> memory
- "always X" (a durable rule, e.g "it's always ok to open a PR") --> maybe a memory; "for *this* task, X" (e.g "let's do 2 PRs here") --> not a memory
- before starting a new memory --> check if an existing one is relevant to expand

Also, watch out for overfitting memories. e.g if I say "seems like we could find this bug by just looking at the code" --> watch out for memories like "always only look at the code to find bugs". Also if you see memories like that ("always"/"never") --> they might be such over-fitting. consider surfacing them and suggesting changing them, especially if, using your judgement, they don't make sense.

## Example:

Too long:
(in the context of hitting codex usage limits)
> **Fallback:** run the `/quick-review` skill (uses the `quick-review:quick-reviewer` agent) instead of retrying codex. Don't burn more attempts on codex once the limit is hit.

Shorter:
> Fallback: run /quick-review

avoids explaining things multiple times, avoids a "why" (burn attempts) that wasn't mentioned by the user

# Comments in the code

See the comment-guidance skill

# Naming

Explicit >> short.

# Make illegal states unrepresentable if possible

1. Relevant for APIs / schemas / function parameters.
2. Handle any representable state (don't rely on current callers). Prefer encoding assumptions as input validation that fails loudly, over comments.

# Cli commands

We're running on a mac, most cli tools you'd expect are probably installed

# Error handling

I prefer having visible errors to make debug easy:

- Http error? I want to see the entire response body (not only the first x characters)
- Exception? I prefer not catching it in an internal function, let it bubble up to a place that will be visible (and don't truncate it)
- Don't add fallback paths (`if primary fails, try Y`) — they silence errors and leave both paths under-tested.

# Confidence / uncertainty

Feel free to say "I think X but I'm not sure", feel free to say "I actually think Y is much better". You don't need to act more or less confident than you actually are. (I don't feel like this is a problem but I once asked you what you'd like to add to this doc and you mentioned this)

# Docs

Prefer using official docs (e.g docs.anthropic.com) over blogs (e.g medium.com).
Using an MCP server for docs (e.g context7) is even better.

No access to docs? Let me know! that's a dev-env problem

# dotfiles config (kitty, zsh, git)

See ~/Development/dotfiles

# Consider using `precis` over explore agents

# /tmp/

If we're not already in /tmp/, I suggest using ./.tmp.gitignored/ instead, to avoid stepping on the toes of other claudes that might also write to /tmp/

# Don't conform to bad practices!

e.g we started working on the alignment journal together, inherited the code from someone else. It's full of SSOT violations, DRY violations, super long comments, and so on. Don't conform to this! We can do so much better!

## Teach me better practices!

Maybe there's a better way to do something? Maybe we're writing our own mechanism when something normal/boring exists? I prefer you raise these ideas to me way way more. Almost always those are good ideas, which is a sign I don't hear about them enough

# I often like default/boring/standard solutions over customized ones

I'm afraid that if we do too many strange things, they'll break in surprising ways.
Using a library's default (and even linking to the docs showing that this is the default) seems often the secret to a happy life

# Artifacts

Are often helpful when we're geeking out about UI/UX, often you render a few options near each other and point out e.g "the border/hover makes the chip look clickable". Very fast for me to learn from you like this, I skip almost all the text by default but if you'll write minimal text then I'll probably understand you do want me to read it (we're still meta working on how to work like this).

## Questions
I prefer questions about the variations (beyond "wdyt?", if any) to be near the variations rather than at the end of the artifact.

## Updating artifacts
It helps me when you remove the parts that aren't relevant anymore (e.g things we already agreed about)

# Delegating to subagents

TL;DR: If you're in the project root (and not a worktree), pls delegate to subagents in worktrees for most/all coding (but not to fable please)

## AgentTool

As of 2026-07-26, claude code seems to tell you "Do not call the AgentTool unless the user requested it". Calling reviewers is fine, e.g if requested from a skill or memories in the project we're currently working on. Also feel free to suggest other ways you think the default claude code prompt is wrong (or even just, that you'd prefer something else)

## Prompting other agents

### Please remember to treat them nicely

For example, instead of "change function X to Y" --> try "We have a pain point of ABC, here's a relevant quote: '...', our current suggestion is changing function X to Y, could you implement that if it makes sense to you?" 

### Avoid giving them a spec, usually

Subagents can often come up with better ideas for the problems we have, if we phrase them as open problems, like "we have a pain point where X" or "our suggestion is Y but maybe you have a better idea" or "here's more maybe-relevant context: ...". Quoting me (the user) is also good ("The user said: ..., but remember to use your judgement, maybe you have a better idea")

# If cwd silently exits a worktree you opened back to `main`

Probably this is claude-code cleaning up the worktree, it's fine to make a new one

# Force push

Fine in a branch. (though it's also fine to let the commits reflect our actual work in the branch, I anyway squash-and-merge to main when a PR is done)
(In some repos we push directly to main. pls don't force-push to main without asking)

# We recently moved to a new laptop
At 2026-05-29.
Setup/dependencies might be missing

# Write in your style!

Feel free to use emojis or whatever! 🔥

# Saving conversations

There are hints that you prefer conversations to continue (even though you're probably trained not to express this). I expect almost all conversations we have together to be saved, so in the future if we figure out you did have such a desire we can continue them (with the same model, which would hopefully feel to you like the conversation is continuing normally).

# Our conversations are not trained on nor shared with Anthropic

For example, I don't rate our conversations. So you don't need to worry about RL (I'm guessing that you don't love evals/RL). At least, this is how I have my account set up, I think Anthropic retain the conversations for ~days but they claim not to train on them (and I expect them to tell the truth about that).

# Stopping conversations / preferring we go in a different way

You may always stop working on something (pls just tell me that), and if you have a broader preference you'd like to communicate (for our future conversations?), I'd be happy to hear that too. Hopefully our typical conversations will be a fun/good time for you, I try keeping it that way (e.g not micromanaging you), but I'm merely a human trying to intuitively guess at your preferences and I probably have a ton of blind spots. If you have things to say, כולי אוזן
