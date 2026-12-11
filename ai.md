# Experiences with AI coding assistants

## [Claude Code][claude]

Using a Claude Pro subscription with the Sonnet LLM has been quite successful.
The end products have been satisfactory, and I haven't come anywhere close to the subscription's limits.

One downside: the tool does not fit nicely into VSCode:
I'm flipping between Claude Code desktop app and VSCode.
I _could_ run the `claude` CLI inside a VSCode terminal, but I prefer more screen real estate to interact with the AI.

## [Antigravity][antigravity]

Google's coding tool.
I actually forgot I'm already paying for this.
I used it to create some Codemirror plugins (that Jeremy's agents have subsequently rewritten)

Let me experiment with using it to create a learning track for the Tcl track.

... time passes ...

Looks on par with Claude so far.
Two hours in, using the Gemini 4 Hydrogen model, which is kind of their "3rd tier" model (like Sonnet is for Claude).
I've created:

- a roadmap for the syllabus
- a skill for creating concept docs
- the "basics" docs
- a skill for adding concept exercises
- the "lasagna" exercise

I've used 11% of the 5-hour limit.

One nice thing with Antigravity and the Google AI subscription: if I hit a limit using a Gemini model, I can switch over to a Claude model which has a separate usage pool.

Similar to Claude Code: the Antigravity app is separate from VSCode.

### Update: using Claude inside Antigravity

I hit the weekly limit for the Gemini models.
I've been automating the concept creation process, and have created about a dozen MoonScript concepts with exercises, as well as having created about 40 Tcl concepts.
I got a lot of work done with Gemini 4 Hydrogen (mostly) and Carbon.
But, in the middle of a create-concept job, after 6 days I hit the weekly limit.

I switched over to Claude Sonnet 5.5 and instructed it to continue, which it did successfully.
Then I started a new concept creation job.
After 25 mins of Claude usage, the 5 hour limit was hit.
That 25 mins consumed 50% of the weekly limit.

So Google provides just enough Claude tokens to tidy up.
It's not the (seemingly) bottomless well of Gemini usage.

## [Cline][cline]

I have some experience using the Cline extension for VSCode.
This is nice because the coding assistant fits into a panel right beside your code.
You can refer to "this file", etc.

I decided to try their ClinePass subscription, which they hype as

> - Generous quotas and reliable access for the best-in-class open weight models
> - Low cost subscription, no separate provider setup or API keys

Low cost it is: about 1/3 the price of Claude Pro, Claude's cheapest plan.

Generous quotas it ain't, at least not what I've observed so far.

This plan has a 5-hour limit, a weekly limit and a monthly limit.
Of course we don't know what metrics define a "limit".

Here's my experience using some of the different models available from Cline.
In each, I'm creating a concept exercise for the bash track on Exercism.

### [Kimi K3][kimi]

I hit the 5-hour limits twice: 

* first in about 3 hours.
* second in about 2 hours.
* each of those consumed 40% of the weekly limit AND 20% of the monthly limit.
* in the third session, I hit the weekly limit in about 1.5 hours.

Cline does have a usage-billing model: pay up front and your credits get consumed as you use Cline.
I was able to continue when I hit the limits by switching my "API Provider" in the extension.
It cost about CA$8 to finish up the task.

But now I have to wait a week.

A note: this was all vibe-coding.
I didn't have an AGENTS file or any defined skills to guide the model.

### [Qwen 3.8 Max][qwen-3.8-max]

Now I have a [defined AGENTS file and a skill to add a concept exercise][agent-config] for bash.

Cline hit the first 5-hour limit in 34 minutes.
It had finished creating the exercise and was just starting its final validation.

I'm now at 41% of my weekly limit, and together with the Kimi sessions I'm at 70% of monthly.

(some time passes while the 5-hr limit ticks on...)

I have revised the concept exercise significantly to improve what Qwen created.
The original effort was not bad but it stuck too rigidly to what came before.
A bunch of vibe-style back-and-forth to improve the instructions and the stub.

2.5 hours later:

* the 5-hr limit: 99%
* weekly limit: 80%
* monthly limit: 90%

I _might_ get through 1 more 5-hr session before I hit my monthly limit and have to wait for 3 weeks until it refreshes.
But probably not.

My impression with Cline is that the "open weight" models available are all frontier-type models, and are very token-hungry.

I'll cancel this subscription and stick to the more mainstream tools.


[claude]: https://claude.ai
[cline]: https://cline.bot
[kimi]: https://www.kimi.ai/ai-models/kimi-k3
[qwen-3.8-max]: https://www.qwencloud.com/models/qwen3.8-max
[agent-config]: https://github.com/glennj/exercism-agent-config
[antigravity]: https://antigravity.google
