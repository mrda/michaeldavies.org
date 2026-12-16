+++
date = '2026-12-16T18:00:00+10:30'
draft = false
title = 'Less Awful With Agentic Development'
+++

# Can I be a less awful developer? Agentic development with Claude Code

I've been writing code for a long time. Long enough to have lived through a
few "this changes everything" moments, most of which didn't. So when people
started telling me that AI would write my software for me, my default setting
was *healthy scepticism*.

I don't think scepticism is worth much unless you test it, so I picked a
problem and had a go. The problem? I'm an awful [AFL](https://www.afl.com.au)
(Australian Football League) footy tipster. Well, maybe not awful, but not as
good as I'd like. Every year I join a tipping competition, and every year I
finish somewhere in the comfortable obscurity of the middle of the pack.
Surely a computer could do better than me?

The result is [awful](https://github.com/mrda/awful), a small app for
predicting AFL game results. It pulls ten years of fixtures and results from
the [Squiggle API](https://api.squiggle.com.au/), stores them in a local
SQLite database, and runs ten pluggable prediction engines over each game. It
then combines them into a weighted consensus tip. There's a polished CLI, a
local web app, a static copy of the web app [hosted on GitHub
Pages](https://mrda.github.io/awful/) that a GitHub Action rebuilds, and a
command that searches for the best consensus weights. Replayed over 2017–2026,
the consensus tips 70.1% of games correctly. That's better than any single
engine, and *definitely* better than me.

It's about 5,000 lines of Python plus about 3,800 lines of tests, along with
the HTML, CSS and JavaScript for the web front end. It only took a handful of
days of elapsed time to develop.

But I didn't write any of the code.

What I *did* write were 146 prompts, and I logged every one of them in
[PROMPTS.md](https://github.com/mrda/awful/blob/main/PROMPTS.md), typos and
all. This post is about what I learnt from doing that.

## Focus on the *what*, not the *how*

The biggest change in how I worked was that I stopped thinking about *how* the
software should be built, and spent all my time on *what* it should do.

That sounds like a small thing, but it isn't. When you write code yourself,
most of your brain is busy with the how: what's the schema, how do I mock this
HTTP call, which library should do the date formatting, why the CSS doesn't do
what I expect it to. The *what* becomes second priority. With an agent doing
the typing, it's the other way around. Nearly all my effort went into deciding
what _awful_ should do, and checking that it actually did it.

Here's a typical prompt, where I added one of the prediction engines:

> 43. Let's add a new prediction engine called "Home ground". This one simply
> picks the team who is playing at their home ground. There's a few gotchas
> with this one. If two teams are playing who share a home ground, say
> Collingwood and Richmond at the MCG, pick the "home team" i.e. the team
> listed first, but halve the margin prediction. If two teams are playing and
> it's not the home team for either of them, i.e. Adelaide and Melbourne
> playing in Darwin, choose the team listed first but with a one point margin.
> Add a reworded version of this requirement to SPEC.md as well.

There's nothing in there about implementation at all. It's all domain
knowledge: shared grounds, neutral venues, and what should happen in each
case. That's the bit I know and the AI doesn't. It's a game changer to be free
to think like this. The very next prompts were about exactly that:

> 44. Ok, let's make a few updates. The MCG is the home ground for
> Collingwood, Richmond, Melbourne, and Hawthorn. Docklands is the home ground
> for St Kilda, Western Bulldogs, North Melbourne, Essendon, and Carlton.
> Don't consider Marrara, Manuka, Traeger Park, Bellerive or Eureka as home
> grounds

> 45. Remove york park as a home ground, and then list the teams with their
> home grounds for me to check

Claude Code knew plenty about Python, SQLite and pytest. It knew a reasonable
amount about the AFL. It did *not* know that Hawthorn's games in Launceston
shouldn't count as home games for this purpose, because that was a judgement
call that only I could make. My job was to bring that judgement. Its job was
to turn it into working, tested code.

I also never told it how to structure the prediction framework, but I did tell
it *what* the framework needed to do:

> R4: We will have a pluggable prediction framework with a common API. For
> these 2 teams at this ground, what does this prediction framework say will
> be the winner? We will then have multiple prediction engines that can answer
> that question (we will specify the functionality of the prediction engines
> later).

That turned out to be enough. Ten engines later, the framework hasn't needed
rethinking.

## Only specify the constraints you care about

If you're not specifying the *how*, you have to decide which parts of the how
you actually care about. My answer was: only a few, and I was explicit about
those.

Right at the start, I set up a `CLAUDE.md` file (the instructions Claude Code
reads at the start of every session) with a few rules:

- **Everything looks premium.** Polished, considered, high-end. *And check it
  visually* with screenshots at desktop and mobile sizes, rather than assuming
  it looks right.
- **Shorter messages.** Lead with the outcome, skip the play-by-play.
- **Never send anything without asking.** No `git push`, no creating repos, no
  publishing, without my explicit approval each time.
- **Log prompts in PROMPTS.md.** Verbatim, typos included.
- **Work only in the virtualenv.** No `sudo pip`, nothing installed
  system-wide.
- **License headers.** GPL-2.0-or-later, with an SPDX header in every file.

Then I wrote a `SPEC.md` with a short list of *Tech Constraints*:

> Under Tech Constraints list python3 for the engine and CLI, using uv &
> virtualenvs. For the web app, html, css, javascript. For local storage,
> sqlite.

And that's about it. I didn't pick a CLI framework (it chose `typer` and
`rich`). I didn't design the database schema. I didn't choose a JavaScript
framework, and it didn't use one. I didn't specify the Elo K-factor. Where I
didn't care, I let it decide. Where I *did* care, such as keeping dependencies
off my system Python, or never pushing anything without asking, I said so
once, wrote it down, and it stuck.

I think this is the most important skill in working this way. It's the same
skill as writing a good requirements document, or giving technical direction
to the team, or detailing the API contract to another team. Over-specify, and
you end up micromanaging, getting worse results more slowly. Under-specify the
things that matter, and you get something that works but isn't what you
wanted. Hitting the right level of detail is a learnt skill, and I got better
at it as I went.

If you read through PROMPTS.md you can see the level of detail change
depending on what I cared about. Some prompts are tiny:

> 24. let's do m2

> 122. S3

Others go into a lot of detail, because the *what* was subtle and only I knew
it:

> 55. Alright, one more prediction enginer, "Travel". Choose the team who has
> had to travel less. For example, if Adelaide is playing Collingwood at
> Adelaide Oval, then Adelaide does not have to travel, but Collingwood does,
> so choose Adelaide. Because Collingwood rarely ventures out of Victoria and
> Adelaide travels every other week on average, increase the margin of
> Adelaide's win prediction. If both teams are traveling, say Sydney is
> playing WCE in Darwin, favour neither team. If both teams are local, say
> North Melbourne is playing Essendon at Docklands, favour neither.

The detail goes where the knowledge is. Short prompts work when the plan is
already agreed. Long prompts are needed when I'm handing over knowledge that
only exists in my head.

A good chunk of the prompts are also *questions* rather than instructions:

> 66. What other prediction engines could we include that are based on
> statistics (and not things like players selected, professional tipsters,
> betting odds)?

> 117. Why did you suggest "site" instead of "public_html" ?

It's a conversation, not a demand. The AI is there to be your coworker, not
your cow orker. Several of awful's prediction engines (Elo, Margin Rating,
Form and Percentage) came from asking what else I *could* do, and then picking
the ones I liked. Notice the constraint in prompt 66: statistics only, no
betting odds or team selections. That's me deciding what I care about, and
leaving the rest open.

## It's an MVP cycle, over and over

The way awful came together is very familiar to anyone who's worked on a
software team. It's *minimum viable product*, iterated. The difference is the
length of each cycle. A cycle used to take a two-week sprint. Here it took
minutes.

The rhythm went like this:

1. **Specify.** Add a requirement to `SPEC.md` (numbered R1, R2... for
   requirements, O1... for out of scope, F1... for future work).
2. **Plan.** Ask Claude Code to plan how to build it, as milestones (M1–M8 for
   the CLI, W1–W7 for the web app, S1–S7 for the static site).
3. **Build.** "let's do m6".
4. **Look at it.** Run it, poke it, read the output.
5. **Adjust.** Change what I don't like, add the next thing.
6. *Rinse, lather, repeat.*

Look at how the prompts were ordered. The first prediction engine was
deliberately simple:

> 16. The first prediction engine should simply be based on which team is
> higher on the ladder currently. [...] What I've implicitly said is that we
> will build the CLI first. Please have a think and see what I'm missing for a
> first pass.

One engine, CLI only. I explicitly put finals, the web app and everything else
into *Out of Scope* or *Future Work*, so there was a clear line around what
"done" meant for the first pass. Then I grew it one engine at a time, tweaking
the consensus weights as I went:

> 52. Let's change the defaults. head to head and stream to 10% each, home
> ground to 20%, ladder to 60%

> 54. reduce break to 5%, and increase home ground by 5%

When there were enough engines that hand-tuning got silly, I asked it to work
out the weights from the data. Then I asked it to turn that process into a
command of its own (`awful retune`), so I didn't need to ask any more. That's
the MVP cycle in miniature: do it by hand, understand it, automate it.

Once the CLI did what I wanted, I said so (prompt 90, "I think the CLI is
pretty much complete, thank you!"), bumped the version, and started the next
cycle on the web front end. When that was done, the cycle after that was a
static site on GitHub Pages.

The fast cycles change what experiments cost. Prompt 81 is my favourite
example:

> 81. Let's try expanding the dataset to the last 15 years. Please give me a
> before and after to see if tipping accuracy improved from doing so.
> Consequently, don't commit until I can digest the results.

> 82. Revert please. We don't want 15 seasons of data based on what you've
> told me.

That was a real experiment with a real answer (older data made tipping
*worse*, because the game has changed), and it cost me two prompts and a few
minutes. In my old life, that experiment would have been a ticket in the
backlog that never got done. When experiments are this cheap, you run more of
them, and you make better decisions.

## Development, testing and debugging

The same cycle covers more than new features. It's how testing and debugging
work too.

From the start, `SPEC.md` said that tests use pytest, with saved Squiggle
responses, so the tests never touch the network. Claude Code wrote tests as it
went, and every milestone ended with the test suite passing and `ruff` happy.
I never wrote a test. I did *ask* for one important one, though:

> 28. Let's do the ladder check you suggest

That produced a test that compares awful's calculated premiership ladder
against Squiggle's official standings: order, wins, losses, points for and
against, percentage, all of it. That's a good test. It checks the software
against an *outside* source of truth, not against itself.

And this is where things get interesting.

### AI testing misses things

The test suite was green the whole way through. awful still had bugs. Here are
some real ones that turned up:

- **The ladder pop-up was cut off in Safari.** A flexbox rule (`flex: 1`)
  inside a dialog with no set height meant Safari gave the table zero height.
  All the tests passed. The screenshots it took (in Chromium) looked fine. I
  found it by clicking the button on my own machine.
- **The deployed site broke on future rounds.** After a deploy, a browser
  could pair a cached old `app.js` with new JSON data. The old code tried to
  format a `null` and fell over with *"Cannot read properties of null"*. That
  bug only exists in a real browser, with a real cache, after a real deploy.
  No unit test was ever going to find it.
- **The GitHub Action wouldn't start.** It referenced
  `astral-sh/setup-uv@v10`, a version tag that doesn't exist, because that
  project stopped publishing major-version tags. That looks perfectly
  reasonable, and it's wrong.
- **The "all engines agree" label was the wrong colour.** It was always the
  same colour, but it should have shown whether the engines were *right*. When
  every engine tipped Hawthorn and the Western Bulldogs won, the label should
  have been red. This wasn't a bug in the code. It was a hole in the spec that
  I hadn't noticed until I saw it.

These have something in common. The tests checked what the code was *meant* to
do, as Claude Code understood it. They didn't check the gaps between the code
and the real world: other browsers, caches, third-party projects changing
their release habits, or what I *actually* wanted to see on screen. An AI that
writes the code and the tests from the same understanding will tend to have
the same blind spots in both.

This isn't a new problem, to be fair. Human developers testing their own code
have exactly the same issue, which is why we have QA, code review, beta
testers and production monitoring. But it's worth saying plainly, because a
big green test suite generated in seconds feels more reassuring than it
should.

### ...but it resolves issues once they're identified

Here's the other half of the story, and it's the part I find impressive. Once
I found a problem and described it, it got fixed, quickly and well.

> 139. Unfortunately there's at least one bug here. The popup for the ladder
> for 2027 Round 1 is cut-off. Can you investigate?

That's all I said. It went and found the `flex: 1` problem, explained why
Safari treats a zero flex-basis differently, fixed it, and wrote a commit
message explaining it all. The cache bug was similar: I reported the symptom,
and the fix went past the symptom to the cause. Every static asset is now
linked with a hash of its contents (`app.js?v=<hash>`), so a changed file is
always fetched fresh, and a deploy can never leave you half-cached again.

> 132. I'm getting this on the workflow run: Unable to resolve action
> `astral-sh/setup-uv@v10`, unable to find version `v10`

That one turned into a pinned version (`v10.4.2`) and an explanation of *why*
`@v10` didn't work.

So the division of labour that worked for me was:

- **The human finds the problem.** Use the software for real, on real devices,
  in a real deployment. Notice when something feels wrong.
- **The AI diagnoses and fixes it.** Describe the symptom clearly, and let it
  go digging.
- **Then make it stay fixed.** Ask for a test that would have caught it, or
  change the spec so the gap is closed.

That's a debugging loop, and it's the same MVP cycle again. It's just pointed
at defects instead of features.

## Code review keeps the cycle honest

If the AI is writing the code and the tests, who is reviewing them?

Part of the answer is that I am. I read the diffs, I read the commit messages,
and several times I told it to stop before committing:

> 119. [...] Let's progress with S1. No commits, I'll review the outputs.

But I'll be honest: when you're moving at this speed, you aren't going to read
every line of 5,000 lines of Python with the care you'd give a patch on a
mailing list. That's where Claude Code's own code review comes in.
`/code-review` reviews the current diff (or a branch, or a pull request) for
correctness bugs, at an effort level you choose. Low effort gives you a few
high-confidence findings. Higher levels dig deeper, and go further from the
obvious. It can post its findings as inline comments on a PR, or apply the
fixes to your working tree directly with `--fix`.

What I like is how naturally it fits into the cycle:

1. Build the milestone.
2. Review the change, *with a fresh set of eyes*. The reviewer comes at the
   diff cold, without the context and assumptions that went into writing it.
3. Fix what it found.
4. Commit, and move on to the next milestone.

That fresh perspective matters. A model reviewing a diff is a different
context from the model that wrote it, so it doesn't share the writer's
reasoning, and it's more likely to ask *"what happens when this is `null`?"*.
It's the same reason we don't let people approve their own patches in open
source projects. Reviewing doesn't replace a human's judgement about whether
the software does the right thing, but it's very good at catching whether the
code does the thing *right*. That leaves me free to spend my review time on
the bits only I can judge: does this behave the way a footy tipper would
expect?

So the cycle grows another step: *specify, plan, build, review, test it for
real, fix, repeat*. If you've worked on a well-run open source project, that
loop should look very familiar.

## The licensing elephant in the room

Now for the uncomfortable bit.

awful is licensed under the GPL, version 2 or later. I asked for that
explicitly (prompts 34 and 35), and every source file has an SPDX header and a
copyright line with my name on it. I'm an open source person. I've spent a
large chunk of my career in open source communities, and licensing *matters*
to me.

And yet, there are questions here that the whole industry is conveniently
ignoring:

- **Who is the author?** Every commit in awful carries a
  `Co-Authored-By: Claude` trailer. The copyright header says *Michael
  Davies*. Copyright law in most places is built on human authorship. If I
  wrote none of the code and only described what I wanted, how much of the
  code is mine to license? The prompts, the spec and the design decisions are
  clearly mine. Is the code? That isn't settled, and depending on where you
  live, the answer might be "less than you think".
- **Where did it come from?** These models learnt from a vast amount of code,
  much of it open source, under every license you can think of, including
  copyleft licenses like the GPL. When a model writes a function, I can't tell
  whether that function is truly new or a close relative of something under an
  incompatible license. For a footy tipping app, the risk is academic. For a
  large project it isn't.
- **Can I sign off on it?** Many open source projects (the Linux kernel,
  OpenStack and plenty of others) use a *Developer Certificate of Origin*: a
  `Signed-off-by:` line where you certify that you have the right to submit
  the code under the project's license. Can I honestly certify the origin of
  code I didn't write, produced by a model trained on code I've never seen?
  Different projects are coming to different answers on this.

I don't have all the answers, and I'm suspicious of anyone who says they do.
What I'll say is that "everyone's doing it, so it must be fine" is not a
licensing strategy. The open source world built its legal foundations very
carefully, and it's strange to see so much of that care skipped in the rush to
adopt AI tools.

## Development in the open

There is one thing about this way of working that I find really encouraging,
though. Done right, it looks a lot like open source.

The reason I logged every prompt in `PROMPTS.md` (and committed it to a public
repo) was to keep myself focused. But it turned into something more useful.
It's a complete, public record of *why* awful is the way it is. Every
requirement, every change of mind, every bug report, every "revert please",
all in order. Combine it with `SPEC.md`, the plans and the commit history, and
anyone can follow the whole development process from the very first prompt.

That's what open source development has always been. Decisions get made on
mailing lists, in bug trackers and in code reviews, in public, where anyone
can read the reasoning, argue with it, and build on it. *Release early,
release often*. *Given enough eyeballs, all bugs are shallow*. The
conversation is as much a part of the project as the code.

Agentic development fits this model surprisingly well. The prompts are the
design discussion. The spec is the shared understanding. The commits record
what was done, and the commit messages explain why. If you develop with an AI
*in the open*, publishing the prompts and the spec as well as the code, then
other people can see not just what you built but how you got there. They can
take the same spec and build it differently. They can spot where you went
wrong.

There's an interesting wrinkle here for GPL people. The GPL defines source
code as *"the preferred form of the work for making modifications to it."* For
awful, what *is* my preferred form for making modifications? Honestly, it's
probably not the Python. It's `SPEC.md` and a new prompt. If the prompts and
the spec are increasingly where the real "source" lives, then publishing them
might be part of what open source has to mean in an AI-assisted world, not
just a nice extra. I find that idea quite appealing, even if it raises as many
questions as it answers.

## So, was it worth it?

Absolutely. I've written a fair bit of software over the years, and I've never
gone from idea to a tested, documented, deployed app with this little
friction. I've stayed focused and brought this little project to a usable
state - that's rare for my personal projects. What surprised me was where my
effort went. I spent less time typing and more time *thinking*: about
requirements, about edge cases, about what "good" looks like, and about
whether the thing in front of me was actually right. Those were always the
hard parts of software engineering. Now they're most of the job.

But it's not magic. It needed a clear spec. I needed to know the domain area
well enough, so I could instruct the AI that Hawthorn's games in Tasmania
don't count as home games. It needed a human to use the software for real and
find what the tests missed. And it leaves some important questions about
authorship and licensing that the industry and the open source community need
to answer honestly rather than ignore.

What's next? Well, wait for the 2027 season of the AFL to start, find all the
bugs I can't see yet, and ask the AI to fix them. Should be an exciting
journey over the next year!

If you'd like to see how it went, everything is in the [awful
repo](https://github.com/mrda/awful), prompts included. And if you'd like to
see whether awful can out-tip me in 2027, the [predictions are
up](https://mrda.github.io/awful/).

*Can I be a less awful footy tipster?* We'll find out next season.
