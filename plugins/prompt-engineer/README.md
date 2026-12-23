# prompt-engineer

Claude guesses the rules you left out. This skill asks you for them.

You have a rough idea for a prompt and say it in one line, maybe by voice. The skill asks up to five questions about what you didn't say, each with an answer ready. You correct what's wrong and get a structured prompt you can copy and use every day.

Before it hands the prompt over, it attacks its own draft: it reads it the way the model, a careless user and someone trying to misuse it would, and fixes the weak spots. With the prompt comes a short note: what it found, and what to handle outside the prompt, such as a permission or a check in your code.

It fits agents and jobs that repeat and follow your own rules: mailbox checks, news briefs, PC cleanup, customer support, product copy, meeting notes, data extraction. If you have already written every rule, you don't need it.

It writes prompts for Claude and other models: system prompts, agents, Claude Projects, Custom GPTs, Gemini Gems, project instructions files for coding agents, and skills.

## Use

Ask for a prompt the way you would ask a colleague:

- "I need a system prompt for a support bot that can look up orders."
- "Make this prompt shorter and safer", with the prompt pasted below or the file attached.

Claude starts the skill on its own when you ask for a prompt. Answer the questions, correct only the defaults that are wrong, or say "ok to the defaults". Say "proceed" to skip the questions.

## What it runs

The plugin is one skill: a single file of instructions for Claude. It runs no code and connects to no service, so it sends no data anywhere beyond your conversation with Claude. Claude reads a file only when you give it one, and writes no file unless you ask for one.

## More

The repository linked from this listing has the full README, with a real example from the request to the finished prompt.

License: MIT.
