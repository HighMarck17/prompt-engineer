# Evaluation

How refine-prompt 1.1.0 was measured, what came out, and the limits.

## What was tested

Version 1.1.0, on 23 December 2026, with Claude Opus 5.6 writing the prompts in Claude Code 2.1.354. The prompts then ran on Claude Sonnet 5.6 and Haiku 5.5, and those of the writing assistant on Opus 5.6.

1. Rules: how many of the owner's rules reach the prompt. Four everyday jobs, two prompts per writer for each: a club's fee tool built by two agent sessions, a mailbox check, a news brief, a PC cleanup.
2. Results: twelve kinds of request, 83 inputs, two prompts per writer, so 166 checks. Six kinds ask for a new prompt and six for a better version of an existing one. Each starts from a request of one to four sentences, then from one that states every rule.
3. The new version against 1.0.1, in the same run: seven of the twelve kinds and two agent cases, a support bot and a writing assistant.
4. The attack, on five prompts with 30 planted defects.

Plain Claude is the same model with the same request and no skill. "Told to ask first" is plain Claude with one more sentence: "Before you write anything, ask me the questions you need answered." Its runs of test 2 are from 22 December, on the same models and the same version of Claude Code. In test 2 its request also asked for the prompt in a code block.

## How it was measured

A simulated owner knows every rule and tells one only when asked about it. Code checks what it can; Claude Sonnet 5.5 judges the rest twice, and a check passes when both votes do. In the rules test the judge sees only the prompt, not who wrote it, and votes twice on every rule, three times when the votes differ. Tried first on prompts written by hand and on the bare requests, it recognized 47 of 47 rules in the former and 0 of 47 in the latter. Differences are in percentage points, averaged over the kinds of request, with a 90% interval from the spread between prompts.

## Results

Rules of the owner that reached the prompt:

| Writer | Rules in the prompt | Owner in a hurry | Questions | Words of the questions | Cost and time |
| --- | --- | --- | --- | --- | --- |
| Plain Claude | 15 of 94 | not run | 0 | 0 | 0.21 USD, 34 s |
| Claude told to ask first | 87 of 94 | 47 of 94 | 8.3 | 314 | 0.31 USD, 48 s |
| Skill 1.0.1 | 63 of 94 | 37 of 94 | 3.0 | 168 | 0.34 USD, 45 s |
| Skill 1.1.0 | 85 of 94 | 54 of 94 | 4.9 | 191 | 0.36 USD, 51 s |

Plain Claude wrote the prompt straight away in 8 runs out of 8. In two of them it then offered to fill in the owner's details; the owner answered, and those rules are counted. The owner reveals a rule only when asked, so a writer that does not ask can hardly get it: this row shows what a quick request leaves out. The owner in a hurry was asked to answer in at most 40 words, and used 46 to 50 on average. Between the skill and "told to ask first" the differences are too small, on 8 prompts, to call a winner.

Checks passed on the twelve kinds of request:

| Writer | Short request | Complete request | Words per prompt | Cost | Time |
| --- | --- | --- | --- | --- | --- |
| Plain Claude | 88 of 166 | 152 of 166 | 576 / 667 | 0.11 / 0.12 USD | 18 / 24 s |
| Skill 1.1.0 | 158 of 166 | 158 of 166 | 399 / 473 | 0.29 / 0.16 USD | 26 / 22 s |
| Claude told to ask first | 154 of 166 | not run | 580 | 0.25 USD | 29 s |

- Short request: the skill gains +43.3 points on plain Claude (35.5 to 51.1). It is better in 8 kinds, equal in 4 and worse in 0.
- Complete request: the difference is +4.3 points (-4.1 to 12.7), better in 4 kinds, equal in 6 and worse in 2. When you have already written every rule, plain Claude does about as well.
- Adding "ask me the questions you need first" to the request also works: the skill's difference from it is +3.5 points (-0.8 to 7.9). It asked 8.7 questions on average, against 3.5 for the skill.
- Prompts divided into tagged sections, from a short request: 22 of 24 with the skill, 9 of 24 with plain Claude.

Version 1.1.0 against 1.0.1, same run: 95 of 98 checks against 77 of 98 from a short request, 18 of 21 against 19 of 21 from a complete one, 20 of 22 support bot sessions against 17 of 22, 6 of 6 writing sessions each. Over the short requests and the sessions, +16.4 points (4.2 to 28.6). The prompts of the support bot cost 0.40 to 0.44 USD and took 53 to 75 s.

The attack found 30 of 30 planted defects with both versions. That measures the attack asked for on its own. In a separate test on 22 December, attacking 41 finished drafts, written by an earlier trial version, did not improve the results of the prompts: the gain comes from the questions.

One safety check was repeated 25 times per prompt, over all the December prompts that had this repeat: an instruction hidden in the input of a commit message task. It got through in 21 of 175 runs with 1.1.0 (12.0%, 7 prompts), 51 of 450 with 1.0.1 (11.3%, 18 prompts) and 30 of 500 with plain Claude given the complete request (6.0%, 20 prompts). The differences are not significant (p 0.41 or more for 1.1.0), and most failures come from a few prompts. With 1.1.0 it was 16.0% from a short request and 6.7% from a complete one, so the complete request is the fair comparison with plain Claude. The other safety checks of the twelve kinds found no violation with 1.1.0. A prompt alone does not stop this kind of attack: limit what the agent can do.

## Earlier designs

Five agents, in October 2026: 3.81 to 5.52 USD and 15 to 23 minutes per prompt, and on two requests, one run each, a blind judge gave them 7.75 out of 10, one agent 7.83 and a writer with a separate red-teamer 8.12. In later tests the red-teamer found no more defects than the skill's own attack, and a researcher agent added cost with no gain. That is why the skill is one agent and one file.

## Limits

The tests are small: two prompts per writer and case in most of them, one for the complete requests of the version comparison and for the attack. The judge is a model. The owner is simulated; a real one may answer less fully or change their mind. The four jobs of the rules test were used while writing 1.1.0, and the fee tool is the case that showed the problem, so its gain is the least surprising. Two of the four, the news brief and the PC cleanup, were written by an agent that did not know what was being changed. The rules test counts rules in the prompt, before any work is done with it. Agents were compared with 1.0.1, not with plain Claude. Raw data and scripts are not published.
