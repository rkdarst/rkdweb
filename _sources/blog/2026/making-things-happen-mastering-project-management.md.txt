---
blogpost: true
date: 2026-12-31
author: Richard Darst
category: book-review
tags: work, rse
---

# Book review: Making Things Happen: Mastering project management

I read the book *Making Things Happen: Mastering project management*
by Scott Berkun.  This is a book on project management, which I picked
up because I wanted a broad overview of the topic to see what we (as
Research Engineers) needed to know to do our jobs.  The author worked
at Microsoft and, overall, had about the perspective I wanted: broad
overview of the topics to see what I am missing. Book links:
[website](https://scottberkun.com/making-things-happen/), [Aalto
library](https://primo.aalto.fi/permalink/358AALTO_INST/i4hkpp/alma999388578506526),
[archive.org](https://archive.org/details/makingthingshapp0000berk/page/n9/mode/2up).

Overall, I got about what I expected.  Yes, it requires plenty of
translation to make the lessons relevant to university projects.  Many
of the lessons made sense and weren't exactly new to me and I could
have done without the book, but I accomplished my goal of having a
relatively complete and consistently presented outline to help when
talking about the topic to others.  I'm glad I read it, but
realistically you might want to look for a shorter book, unless you
are a full-time project manager or similar.


## Summary

The book's main point is that big projects require many people, and
coordinating people is hard, yet there are known strategies that work.
Big projects let us do more than we could alone, so it's important to
know how to do this.

I'll add my own opinion when I say **it is more about people
management, not project management**.  You don't manage the "project",
you manage the people and keep them working towards the same goals,
which is not easy, given that everyone has their own view of the work.
So, **a lot of the role of a project manager is keeping people's
mental models about the project aligned and compatible**.  This can be
both within the team, and between the team and the outside customers.

A lot of this work is just **making and maintaining personal
connections** to complement bigger meetings.  Also, a lot of it is
making and keeping various lists and documents up to date.  Lists and
documents are not the project, but they are very important to keep
people aligned, and someone needs to do it.  Most people working on a
project prefer to do the actual work, and this meta-work can often be
forgotten if someone isn't responsible for it.  Thus, the PM.

The various documents (which do *not* need to be formal documents, but
it is useful if they are written somewhere) cascade down from big
visions to specific work.  By cascading these, you get more and more
specific, and if questions come up you can look at the higher-level
document for guidance and not have to re-open the whole discussion.
Plus, you need to make sure the big vision is in place before you can
start on the specific work.

* **Vision:** what's the overall goal?
* **Deliverables:** what do you actually want to end up with?
* **Work breakdown structure:** what do you actually do?

One recurring thread is that the PM can use "guerrilla tactics" (all
their personal connections) to get stuff done.

The three biggest deadlines are "planning finished", "main work
finished", "testing finished".


## My main take-away lessons

For my own team, my biggest take-aways are below.  These can apply
both to customer projects, but also our internal work when we need
multiple people to be aligned to get something done.

* Taking time to make proper visions and plans let us work faster
  later, when things get chaotic.
* **Being able to prioritize better.**  We have various big directions
  (anywhere from direct customer projects to internal development), and
  within each of these categories there are more things than we have
  time for.  Is it clear what gives us the best benefit?  Is it clear
  to *everyone* what these are, so that people can confidently direct
  their own work?
* **Saying no.** When there is too much to do, we need to say "no" to
  things that aren't the most effective.  We like our distributed and
  independent nature, but **I think our leaders should say "no" or
  "not right now" more often than they do, to keep us focused.**
* **A purpose of a project manager is to maintain all the personal
  relationships.**  Not everyone can know everyone and every thing.
  We delegate this network-forming to certain people so that others
  can be efficient.  I think this is part of the reason we don't have
  dedicated project managers on the smallest projects.
* Unlike what is in the book, our design process is much more
  collaborative *with* customers (researchers using our services)
  {inote}`I'm not saying the book didn't say to do it collaboratively.
  We are just much more than even normal projects`.  We can't always
  rely on the customers to have the technical vision, so we need to
  work with them much more than described in the book.
* Following up to the above, the outcome (technical product) can't
  always be known at the start of the project.  This means that
  sometimes, the vision has to be a broad research vision, not
  technical product vision.  This is, in fact, quite demanding and the
  reason we are researchers, not software developers.  **To be very
  specific, that means we often need to know a lot about a customer's
  research direction to understand their vision and how we might
  accomplish it, and incorporate that into the vision, not just what
  they think they want.**
* If you can't decide, then decide who decides and support them.
* We should take enough time for planning, doing, and testing.  The
  book proposes 1/3rd of the time for each of these as a first
  approximation... which at first seemed like a lot, but in the end I
  agree we could spend a lot more time figuring out what to do and
  fixing it up.  Our three most important milestones are exiting from
  each of these stages.

As I have said elsewhere, we may often have to break down a RSE
project into several phases, where each phase has some research
benefit even on its own and provides insight to what the next phase
should be (compared to larger, monolithic, all-or-nothing project
ideas).  This takes time and skill.

Do we need project management?  Yes.  Do we need a project manager?
Probably.  Do we need a dedicated project manager?  I still think most
projects do not - most of our projects are just too small to take a
dedicated person (and to be honest most are too small to need more
than one person with full focus on it {inote}`as opposed to supporters
who will provide advice on their specific fields of competency when
requested.`).  **This means that we all need to know some of the
topics of this book, to manage both the projects and manage up to the
customers, since they are usually not the best at project
management.  Our skills need to compensate for this.**


## Detailed commentary

Below, I have detailed commentary on every chapter in my typical
format {inote}`this time, I kept notes as I was reading, and I edited
those to save time.  So this review may be longer and less focused
than others.`.  First, I describe what the chapter says in normal text
(so I am mostly rephrasing the ideas from the book, not giving my own
ideas), and then the following paragraphs in **bold** tell how I think
it applies to me and my audience (mostly Research [Software] Engineers
working in universities), or very important points from the book.  You
can start with reading only the bolded parts.


## (1) A brief history of project management (and why you should care)

We can learn a lot from past failures - don't try to invent things
yourself.  A lot of project management is more of an art (of applying
contradictory guidance at the right time) than a science.  An
overwhelmed project manager can retreat to data and visualizations
instead of personal relationships.  Try to avoid doing this, since
this isn't what a PM should focus on.

**Even if we mostly work alone, there are things to learn about
project management.  I agree it's more of an art than a science, and
something that I think we can get better at - if nothing else, to
better "manage up" to the customers who often don't know exactly what
they need even when we are working alone.  For our team's internal
work, these lessons will help keep us aligned.**


## Part 1: Plans

The first part is about making plans.  There are various documents and
processes here, but to be honest using the whole process is
heavyweight for our kind of work.  However, the *spirit* of these
processes does very much apply and can be a good guide for working
with customers to figure out what they need.

**Regardless of a project's size, it is worth making sure the broad
vision is clear first, then translate this to the scope of work, then
translate this to what happens.**


## (2) The truth about schedules

* A schedule is a forcing function to make people confront the actual
  reality.  Even if it won't be kept, it is useful to know what the
  expectations are.
* The book proposes, in general, that one third of a project's total
  time allocation is making plans, one third is doing, and one third
  is testing.  **You might think that in our RSE projects, this isn't
  right, but actually it has a good point (possibly including
  prototypes and similar studies).  For some of our projects, we can
  probably spend much more time figuring out what their actual needs
  are.  And we could schedule much more time for improving things
  after they go into production.**
* The schedule gets more accurate the further you get in the design
  (and work) process.  Do schedules fail or do you just get more info
  you didn't have before?  Include the unknown factors.

**Since we work in research, we can't make nearly as accurate
schedules as with other types of projects.  Still, the "forcing
function" idea is useful and it provides a basis for discussing the
status with our customers.  It also protects us from projects that go
on too long.**

**My first thought is to estimate how long it is to do the work, then
multiply by three, then use that as a discussion basis - of course
fully transparently to the customers.**


## (3) How to figure out what to do

You have to figure out what you want to do, then figure out how to do
it, then do it.  In that order.

* Always know: Who has requirements, design, technical, and budget
  authority (four separate things).  How will these matters be reviewed
  and updated?
* The plan needs to be recorded so that it can be referred to,
  discussed, and updated.  Form doesn't matter as long as it's done.
* There are a variety of planning documents that cascade from general
  to more specific.  Some are more business-oriented and some more
  technical, and you need to make sure you take into account all the
  different perspectives (business, technical, customer).
  * Vision/scope: broadly what do you want to accomplish?  The vision
    is broadly what is accomplished or made possible, and scope is
    initial narrowing down for how it happens.
  * Specification: what will actually come out?
  * Work breakdown structure: the steps to get there.
* The chapter provides various questions to ask during the planning
  phase.  See the actual book for more info.
* It is critically important to understand what your customers need,
  and it is hard to do this well.
* The chapter doesn't talk about how one can figure out the
  requirements, but does mention "problem statements" which is
  basically "user stories" that we are used to.

**Figuring out what customers need is indeed one of the hardest parts
of our job, and why we are research engineers and not software
developers.  I don't think the chapter gave me any great new ideas,
other than yes, think about it.  I like the emphasis on cascading
documents from vision to specifications to work breakdown structure,
and I think it somewhat matches our current template planning
document.**

**I'd recommend we keep "Vision, Specifications, Work breakdown
structure" in mind when starting new projects and make sure they are
minimally written somewhere.**


## (4) Writing the good visions

* The project vision is what sets off everyone on the same track.  It
  needs to exist, otherwise there is no chance of coordination.  But
  at the same time, you need to make it the appropriate level.
* Properties of a good vision
  * Simplifying (answering more questions than it raises, this also
    means it should be not treated as too rigid)
  * Intentional (goal-driven, sets the first goals, good goals are SMART)
  * Consolidated (combining all the relevant things into one place,
    but also not too long - separate out the supporting material)
  * Inspirational (connecting to real problems to solve and why, not
    just tech problems)
  * Memorable (makes sense and will stay with readers.  Part of this
    is not being too complex.)
* It should be written well, which means not too complex and not too
  long.  Complex thought doesn't mean complex presentation - don't get
  them confused.  Iterate with meaningful feedback.  Can you get
  someone to poke holes in it for you?
  * One primary writer.
  * Can it be made visual?
* The vision is a living document and can be updated.

**As I have said above, I think this is something we can improve when
starting projects.  The outcomes of research are unknown, almost no
one can come to us with the exact result.  This why we need to be
research engineers, not software developers.  Most researchers have a
vision, but it isn't always well communicated.  We need to compensate
for this by talking to get it out of them and make sure we are on the
same page.**

**For our internal work, we also need better visions.  We have many
people with many interests, yet we need to focus our work on a limited
number of tasks to get them done well.  We could more time in
development days planning visions of the next N months, so that we can
avoid spreading ourselves too thin.**


## (5) Where ideas come from

This section is about getting ideas - basically, the brainstorming
phase of things to go from requirements to solutions.

* Start with quality requirements.
* Plan for many iterations - each iteration raises more questions.
  You need to iterate through many bad ideas to get to the good ones.
* Hunt down
  * erroneous assumptions
  * missing information
  * priorities
  * ambiguous language
* At first, design space gets bigger.  Or at least you hope it
  does. If it doesn't get big enough, you way be over constrained and
  need to check the requirements again.  A short feedback loop
  makes good outcomes (this is why small organizations can get a lot
  done).
* Think out of the box. This is good, but also you need to know the
  limits (design space, time, etc.). But realize that good application
  of basic ideas usually gets you farther than new radical ideas.
* Good questions can help make good ideas.
  * Focusing questions highlight an area to focus on **(magic
    question: "what is the problem we are trying to solve?") can be
    asked anytime**.
  * Creative questions: expand search area to new ideas.
  * Rhetorical questions: bad, shut down conversation by making a
    power imbalance.
* Brainstorming game: someone says an idea and every response has to
  be "yes, and...".  Keep going and you rapidly expand the idea space.
* Start with customer experience, or at least focus on it enough.
* Ideas can go top-down and bottom-up at the same time.
* Make some sketches.

**Most of the above is fairly standard brainstorming stuff, but it's
nice to see it in one place.  Expand the design space, then decide
what to use from it.**

## (6) What to do with ideas once you have them

This is about narrowing down all the possible ideas to decide what to
do (setting the specifications). If you can't set the specifications,
you can't do the work.

* You need to slowly contract all the ideas down smoothly to a single
  specification - don't make it a surprise.
* Thing you can do: have good checkpoints (such as N proposals by this
  date and narrow down N over time), and come with a prototype early
  which helps guide the design process.  For example, by X date we
  will be at a shortlist of three ideas, and by Y date we will select
  one.
* Accept that things do not perfectly go down to one solution. There
  are always things that come up and the plan needs to be adjusted.
* Affinity diagrams - groups on a wall with sticky notes to simplify
  into some groups. Groups help to understand the design space.
* Prototypes help (measure twice, cut once).
* Don't undervalue prototypes. Start with user-visible parts for the
  prototypes, but also engineers can try to figure out some backend
  parts (separately). Use them to make sure everyone agrees. You can
  have multiple prototypes to compare.
* An "open issues list" is good to keep as an overview. It can
  naturally fit to the PM's work. There are two types, those to be
  solved before and after specifications.

**This is also something we need a special focus on, since we are part
of research.  It isn't clear what the best idea is, and is definitely
an iterative process for us.  We need to educate the customers enough
so that they can be a part of this iteration and give meaningful
feedback.  The idea of prototyping is relevant, especially with
LLM-generated code.**

**I would like to see more of our projects go through the "3
proposals" (or similar) phase where we write down our best ideas,
understand the trade-offs, and then decide.  Even if** we **know which
one we would pick, it helps to explain the trade-offs to our
customers.**


## Part 2: Skills

This part is a deeper dive on specific parts of project management.


## (7) Writing good specifications
* Specs do three things: ensure building the right thing, provide a
  schedule milestone, allow deep review. They only solve certain
  problems, so make sure you know what those problems are for your
  project.
* Separate the design from planning, otherwise neither may come out
  well
* Avoid trap of combining design docs with how to build it.
* Like teachers, good specs can make things simple by removing
  unnecessary details until it is time to explain them (which may mean
  you need separate documents).
* Don't let the spec become one person's work diary - this is not
  useful to other people who only need to understand the spec. Maybe
  keep a separate open issues list.
* Different projects need different amounts of time on spec writing:
  the more time spent, the less uncertainty later.
* Managing open issues (already at the spec stage) is important, it
  lets you narrow down the planning and improve the prediction.
* The purpose of reviewing the spec is to make sure that everyone who
  will need to do the work agrees with it.
* Spec reviews in-person or in small groups, expect everyone to read
  the spec or not attend.
* The author finds it in best to first take questions (everyone has
  read it, right? - so no need to walk through it) and then do a
  review of open issues, then decide if a follow-up meeting is needed.
  It should be simple and to the point.
* However, overly long specs can be a bad sign, too (either of no one
  reading them or management by spec).

**The lessons above still apply to us - we need to know what we want
to do before we start it, but as the pattern goes, things are a lot
more uncertain in our work.  I expect it's hard to get senior
researchers to have time to engage with the spec, and we almost
certainly need several iterations as we try things and they don't
work.  Also the spec is probably less detailed than an industrial
spec.**

**Still, in RSE projects we need a point where we clearly tell our
customers what the plan is, and it needs to be written in a way that
is understandable and readable to everyone.  We might have a broad
summary for customers and details which RSEs will review.**


## (8) How to make good decisions

* The chapter starts with an anecdote about how Project Managers were
  interviewed about how they make good decisions, but admitted it is
  often intuition and experience.  So, basically, not stuff you will
  learn from a book.
* Good PMs know how to spend their time.
* Lots of formal methods for decision making, but realistically they
  are not that heavily used (and probably the actual decision is when
  to apply each method!).
* Worth thinking about the stakes of each decision. The book gives
  some considerations, but basically don't waste time on decisions
  that are easily reversed or changed later.
* Types of decisions: singular and comparative. Singular is looking at
  options sequentially against a criteria (you accept the first
  acceptable option), comparative is evaluating them all together to
  find the best of all options. Know which you are in and don't waste
  too much time on the first category.
* Making pro/con lists is simple but can help organize things, and the
  author has usually found it is a good balance.
* Some people are afraid of writing down thought process, maybe
  because they are afraid they will be judged for not being able to
  keep it in their head.  I guess others are afraid that it will
  create too much verbosity for the customers.
* "Do nothing" should be on the pros and cons list as an option.
* Also Occam's razor - simplest solution may be enough for now (also
  easiest to update later because the lowest sunk cost).
* Data can help but only up to point - the decision still has to be
  made. Beware of many ways that data can lie or be wrong, or the
  communication chain can give wrong information.
* Realize there may be no good decisions, or good decisions can lead
  to bad outcomes. This is part of leadership. Don't be too hard on
  people (including yourself).
* Review decisions after making them to keep learning the book gives
  some sample questions.

**First off, this chapter made me think about how we make decisions
along with customers.  We often know more than them so we need to use
good strategies to tell them what they know (pro/con list), limit the
decision space, and give recommendations.  I really like the ideas of
"nothing" or "simplest decision for lowest sunk costs, so it can be
changed later when we know more".**

**For our teams internal decisions, it's usually the other problem:
too many people with opinions and too many options.  We need to use
some of the strategies above to time-limit the decision process and
get stuff done.**

**In the end, I agree that decision making is more an art than a
science.  We can too often get stuck on it, so I think we should
establish the parameters, establish who makes the decision, then
support them to do so quickly.**


## (9) Communication and relationships

* Tower of Babel story: one possible message is that you can't succeed
  without communicating (compared to the usual message about the
  hubris of humans).
* Speed of communication is no longer the issue, it is quality (and I
  would say quantity - there can both be too little and too much).  So
  be concise.
* In modern day communication is usually peer to peer.
* Quality comes from relationships and a PM is a natural person to
  develop these relationships. They don't have to be the most
  extroverted or whatever, but they have to be able to form a network
  and use it.
* Five step model of communication:
  * Transmitted,
  * Received,
  * Understood (may require recursive communication for clarification),
  * Agreed,
  * Acted upon.
* You can use the above framework to diagnose what is going wrong.
* **Common communication problems: assumption, lack of clarity, not
  listening, dictation (ordering others around), problem mismatch,
  personal attacks, derision/ridicule/blame.**
* Purpose of a PM is to get the best out of others but this is hard
  because how do you do that without annoying others by communicating
  with them?
* **Some communication problems come down to unclearly defined
  roles. In this case work on that. One way is a chart my
  responsibilities / joint responsibilities / other person's
  responsibilities.**
* It is hard to help people do their best. Start with asking what they
  need.
* Other ideas: Follow advice, challenges, demands, inspiration,
  clearing roadblocks, reminding people of roles (what can be
  delegated), reminding of project goals, teaching, asking.

**I'm always talking about our need to improve communication, and I
still think that.  I don't know if there's a lot new in this chapter.
I do think that conciseness is important and we should take more time
to communicate concisely (we should think about what we want to
communicate before sending it).  And the "agreed/acted upon" part of
the model is important, yet we sometimes forget to think about what
action we want (and ask for that action).  I also think this
"communication problems are unclear responsibility problems" part has
good point we could clarify more.**


## (10) How to not annoy people: process, email, and meetings

My team often complains about annoying processes, and this chapter has
lots of good thoughts on the topic.

- This chapter is about how to make processes that don't annoy people
  (by being too bureaucratic).
- Properties of good processes? Accelerate progress, prevent problems,
  make actions visible, have a way to change the process, people
  impacted by the process are in favor of it.
- Consider cost of adopting a process vs cost of not (calculated over
  time). Includes learning and the risk of failure avoided.
- Pilot processes with small groups of interested people.
- When annoying processes are imposed from outside your team, as a PM
  you can: shield (handle it for your team), bet against (propose an
  alternative), ignore (either justify it later, or no one end up
  caring).
- **"Pascal, the mathematician for whom the language is named, once
  wrote, 'If I had more time, I'd write a shorter letter.'"**
- Email etiquette. Concise and direct, offer a deadline, prioritize
  what you send (don't send too much), don't assume people read, avoid
  long details (get to the point they need to know), avoid FYI emails
  unless labeled, use the phone (or your feet) to support.
- Meetings: can be a big waste of time or energizing. Good
  facilitation can make the difference.
- In meetings, establish host position, listen and reflect, direct the
  conversation, end conservation (time limit), take notes for history.
- Know types of meetings: highly interactive (small), reporting and
  moderate discussion (medium), large status reports and visions.

**There are lots of things to think about here - both how to deal with
university-imposed processes, and how to scale our own team's work as
we get bigger.  The above things are kind of obvious when you think
about it, but we need to applying them better.  I think many of the
problems with processes probably come from not having a clear vision
on what the process even should do.**

**For my team's most-annoying externally-imposed processes, we could
be more active about proposing concrete alternatives instead of
analyzing them forever.**


## (11) What to do when things go wrong

This chapter is how to react when things go wrong *during a project*
and you need to adjust the plan on short notice.

- In short, do all the things from the previous chapters, but
  faster. Get needed people in a room to make decisions. Make it clear
  the urgency. Etc.
- The book has a list of what common problems come up, and they are
  almost all about communication or misunderstanding: Gap between
  reality and the current plan. Confusion about what the gap is, what
  is causing it, and if it even exists. Unclear how to apply resources
  to the gap.
- So as I like to say, this is about people, not tech.
- You can teach theory about how to solve problems, but to really
  learn the practice you need to learn from challenging or failed
  cases (simulation exercises).
- "In haste, mistakes cascade. In deliberation, they instruct." - some
  quote which talks about analyzing things after the fact
  (post-mortems, accident reports, etc.).
- Taking responsibility can help defuse things and move faster.
- Damage control guide: full all-hands communication. Find the point
  of agreement. Most recent known good state. Can problem be isolated?
  Can more resources be applied?
- **A section on conflict resolution I won't go into details on, but
  there is a point on the interests vs positions of others. When you
  have a conflict with someone, try to find their abstract interests
  and don't focus on only their current positions.**
- Knowing clear roles.
- Clear chain of command for decisions. The more pressure the more
  clarity is important. (Of course, the decisions can be delegated or
  made collaboratively, just make it clear.)
- Pressure types: {positive, negative} × {natural artificial}. Manage
  pressure and stress, don't let people get burned out. This is part
  of management responsibilities.
- Feelings about feelings when under pressure.  Sometime one feeling
  makes you feel something else, like having a bug pointed out makes
  you sad, and being sad makes you angry. Then you express the
  anger. This can be result in unexpected reactions especially in
  large groups where everyone has a different context. Be aware of
  this.
- Hero complexes. Heroes like saving things from danger, but they
  might also start making danger so that they can become the savior.
  One other interesting situation pointed out was when bad management
  makes the need for heroics... and they feed off of each other (bad
  management decision -> need for a hero -> everyone gets
  something). So be careful around this. It can be good to have a
  review when heroism happens to try to avoid it in the future.

**Overall our team is good at handling things going wrong, since it
happens so often in research.  I think the main lesson here is to
realize something is going off-plan and establishing quick
communication (all the right people, express the urgency) about it, so
that a decision can be made quickly.  I like the point about how all
the standard project management strategies still apply, but you have
to apply them even faster.  Ideally all your previous planning work
will help you to fix the problems faster.**


## Part 3: Management

This part talks about how to manage the different portions of
projects.


## (12) Why leadership is based on trust

Overall this chapter is a standard description of leadership.

- Most leadership is not dramatic, it is helping your reports get
  stuff done well and reliably.
- Trust is very important.
- Commitment (doing what you say, goes both ways).
- Some standard thoughts on using power. Be wary of using granted
  power, since it leads to environments where everyone is just trying
  to use their power with each other and not very collaborative. I can
  think of my standard quote "the best way to sabotage someone is to
  do exactly what they want."
- It becomes harder to trust others the larger an organization
  becomes.
- Technical organizations and especially computer science
  organizations sometimes have the problem where asking for help isn't
  the culture or you get passive aggressive answers. (RTFM)
- Delegations should be public so everyone knows the expectations.
  Then, don't get in the way of the person you have delegated the task
  to.
- Trust is insurance for tough times ahead. Instead of panicking,
  people know there is someone to help solve it.
- Things about feedback - must get honest feedback from your reports.
- Trust when mistake are made - don't blame but realize that they are
  to learn. Don't blame in real time.

**I think that most things in this chapter are not that surprising.  I
think it is a good point that trust is needed for when things go
wrong: people will then trust you to handle it well and you can get
about solving the problems more quickly.**


## (13) Making things happen

I think this is the main chapter that gets right to the core of "how
to manage projects" as opposed to different processes and support
skills for project management.

- The chapter starts with a discussion "what skills make a good
  project manager?" and it settles with "it can't really be defined
  other than catalyzing things to make them happen."
- A lot of it is making sure priorities are known. This requires some
  strategic thinking, making ordered lists, and making sure that
  everyone knows the contents of the lists.
- The three most important lists are goals, features, and work items.
- **Priorities are power. They let you know the answer to many other
  questions without having to re-open the debate from first
  principles.**
- **You need to be able to say "no". There are many good ideas but
  saying "no" to keep people focused is the most powerful thing you
  can do.**
- **Prioritization is the PMs job and it is their responsibility to
  say "no".**
- **Master the ways to say no: "it doesn't fit priorities", "only if
  we have time", "if [impossible thing] happens first", "maybe next
  release", and even "just no".**
- Keep it real: call out things that seem wrong - if you don't, who
  else will? This is very important. The book calls this "calling BS",
  which is an appropriate description. It even proposes having some
  common reality check questions that anyone is allowed to ask at any
  time (even posted publicly).
- **If people know they will be pushed hard, people will prepare for
  it.  Don't let people get away without doing their homework.**
- Critical path analysis, both for the engineering work and the
  decision making.
- Be relentless. Don't give up, don't avoid conflict, don't say "it's
  someone else's problem".
- Be savvy. Work smarter, not harder. You need a wide variety of
  skills, not just engineering. People skills, organizational skills,
  organizational knowledge, etc.
- Big section on "guerrilla tactics" to get things done. It is worth
  reading the original list.  Basically the PM has a large personal
  network and can use it to find information and exert pressure to get
  things done.  I really liked this description.

**More than anything, the job of a PM is about making sure people are
working on the right things.  To flip it around, the one making the
prioritization** is **the project manager.  I'd argue that if the one
setting priorities (on a day-to-day basis) is not managing the work,
this needs some adjusting.  If the project is complex enough that
priorities need a lot of thought, it needs a project manager.  But at
the same time the project manager could be the main worker.**

**Being in a university and working in research, we have a lot of
independence.  I think we could do more PMing to keep our team focused
on its priorities, and that means a PM needs to keep track of these
(making the lists, making them visible) and saying "no" when needed.**


## (14) Middle-game strategy

This is about the stage after the plans are made and before the final
bugfixing of something that is in feature-complete.

- Mid-game can be seen as the steady state in the middle. Keep things
  going. (personal note, it seem important to get to a middle state
  where things are steady state, as opposed to always updating the
  plan!)
- **Metaphor to large vehicles. Larger vehicles have lower power to
  mass ratios, and then change directions slower. The larger your
  project, the more you need to think ahead.** Projects can have
  nonlinear responses to forces, making control even harder.
- **"Fly ahead of the plane" by being aware and of what is going on.
  This means keeping your cognitive understanding ahead of what is
  actually happening.  This is the job of the project manager, since
  others are focused on a smaller problems.** Constantly question the
  state. The author proposes some tactical (daily) and strategic
  (weekly) questions which should be periodically asked.  The book
  gives some good questions to ask, and I'd recommend you check it
  out:
  - Tactical: "what are our goals and commitments?  Are they still
    accurate?"  "Is what we are doing today contributing to our
    goals?"  "Are work items being completed in a way that satisfies
    the requirements?"
  - Strategic questions: "What is current probability of meeting the
    next milestone at an OK quality?"  "What adjustments needed to
    improve this probability?"  "How do we make the adjustments?"
    "What are the biggest and most probably upcoming risks?  Do we
    have a plan for them?"  "How might the world have changed without
    us knowing?"
- **Know and be able to tell the difference between having a lot of
  work (you are busy) and the plane getting ahead of you (you are
  losing understanding).**
- Most PM work in the mid-game is similar to at the start, but stakes
  are higher because things are in motion and there is much higher
  chance of breaking things. You need to both be faster and more
  cautious as time goes on, and that usually means be more
  conservative.
- Then, consider the actual work pipeline. Your main task is to make
  sure the pipeline stays full and progressing (like a CPU pipeline
  staying full). What is blocking current work? What work is coming up
  (prepare it, prepare the briefs for the team) and what could block
  it? Was recently completed work actually completed? In some ways
  this is the core loop of a PM in the middle-game.
- How do you manage the pipeline? You can rely on the initially
  planned work breakdown structure (making the WBS and following it is
  conservative option), or be more aggressive and rely on the PM to be
  thinking enough ahead during the mid-game (which requires more
  skill). Either works but make your choice.
- The middle game is about completing things (not bug fixing). Have a
  public view of how much is completed and keep it updated.
- There are various of the standard quotes about how plans are
  essential but always change. Plans are the starting point for
  change, not the exact schedule. Plans have a built in range of
  changes that can fit without needing to make bigger changes.
- You often have to deal with outside forces (mystery management)
  imposing changes. Think about these and react appropriately
  considering the probability and how far along you are.
- Change control. The usual: have a decision process and the sooner a
  change is made, the easier, and make sure the right people give
  feedback and there is a clear go/no-go decision. Compare this to
  research where the end goal is not always known, so there are many
  changes.  In this case make a more agile plan from the start.

**We see more of "the PM needs to keep ahead of things and clear the
way for others".  I like the metaphors about not letting the plane get
ahead of you, which I have seen before.**

**Most people working on the project are focused on their individual
parts.  Only a few people (such as the PM) have time to keep up to
date with the overall vision.  Make sure there is at least one person
keeping track of this and staying "ahead of the project".**

**Do all of our projects need separate project managers or even
multiple people on them?  I still think "no", but that means that the
job of the things mentioned above has to go to someone working on the
project, and it** is **a different kind of job they need to be
prepared for.  Our team leaders can help with this, but in some sense
everyone on our team needs to know how to be a PM for their own
work.**


## (15) End-game strategy

This chapter is about meeting deadlines towards the end of projects
and finishing all the last things.

- If you overwork for a deadline (crunch time), you begin work for the
  next deadline slower and less efficiently.  The author proposes that
  the loss for the next deadline is more than the gain for the current
  deadline, so be careful about over-working.
- Three biggest deadlines are design-complete, feature-complete, and
  test-complete (three thirds (planning, doing, testing) from chapter
  2). Define what the different exit criteria are for each of these
  deadlines.  These are our broadest milestones.
- **Plane metaphor with angle of descent towards the completion
  (finishing off items). Descending at too steep an angle is unstable
  and you need to adjust. "It is easy to land a plane, it is hard to
  land a plane so that you can take off again".** And note that people
  tend to do the easiest work/bugs first, so the descent rates slow
  over time. Plan this in the schedule and don't be over-optimistic.
  **You need to control the descent rate.**
- Make the status visible to everyone, e.g. daily builds and bug
  count. Some stuff about bug tracking that is pretty much standard by
  now.
- Elements of control. Review meetings (with senior management or
  customers - the larger the project, the more formal), triage, war
  team (focused, efficient meetings of senior leaders to set short
  term priorities.)
- End of the endgame is very unstable since anything you do have the
  potential to shift everything. It is hard to stay at zero bugs. It
  is like touching Jell-O, each touch makes vibrations that last a
  while.
- Release candidate: this needs testing and if not OK then back to war
  room. Once there is a release candidate, a different set of people
  need to go into high gear (testers, etc.) and they need to be ready
  for it.
- Postmortem after in is finished and before the parties. Leadership
  need to make sure this happens. You might consider hiring on
  outsider to work on the postmortem, since by then you will be so
  exhausted.
- Celebrate completion properly.

**The end game is about someone having the overview and keeping people
aligned to finish it all.  I liked the "war room" metaphor where you
make sure the right people are frequently available to prioritize
things - with some of our projects, the customers can disappear
towards the end.  This is not good: the customers have to be around to
do the prioritization and finalization.  Of course I also like the
plane metaphors.**

**In research, it can be hard to come to an end, since we didn't know
the end when we started.  We need to plan for this and do our best to
define the exits from the three stages (plan/development/testing) as
best we can, and keep those exit criteria updated - this is what can
keep us aware of the current goals.  This can be for different phases
of the project (building up slowly to the final goal).**


## (16) Power and politics

Big summary: there are trade-offs and not everyone gets their
way. This means people want to influence decisions.  You shouldn't see
this as bad, but you should work to use it.

- Politics is just the art of governing and not a dirty word.
- **The more power, the more constraints. It is not easy being in
  charge and we usually don't know the constraints that our leaders
  are operating under - so we should give them some slack.** Instead
  of complaining, can we learn those constraints to understand the
  situation better?
- Blame doesn't help anything and usually hides the true complexities
  of the situation.
- Two types of power: granted and earned.  (Power can include anything
  from the power to reward people, knowledge, who you know, etc.)
- **Lack of clear goals increases the chance than negative "politics"
  happens.  In fact, the definition of "bad politics" is misuse of
  power.  Also, things can vary a lot: what is good for different
  people, or people's impression of what is good for the project.**
- Reasons for misuse of power: process motivation vs individual
  motivation.
- Process reasons: unclear decision making (everyone needs to try to
  use their own personal power to get their opinions heard),
  misunderstanding, miscommunication, lack of accountability, unclear
  resource allocation, weak or toothless goals. Unclear goals is a
  root cause of many of these. I see signs here of the "tyranny of
  anarchy" thing I read once. To me this says we need to be
  transparent.
- Motivational reasons: altruism, self-interest, ego, dislike. These
  aren't necessarily bad but need to be kept in check and put to
  better use.
- Preventing misuse of power.  Keep goals known.  The book gives four
  questions that should always be askable.
- **Solving political problems. The book gives a fairly good strategy,
  mainly**
  * **clarify what you actually need (the first step of "managing
    up": asking for what you need),**
  * **figuring out who has the power to get it for you (then
    understanding their perspective, who they trust, and not relying
    too much on group decisions - target individuals),**
  * **assess what you want to do (is this a worthy battle?),**
  * **then use some of the tactics in the next section.**
- Basic ways of asking: direct (ask the person), flanking (ask people
  around then ask the person), indirect (ask others to ask for
  you). Basically think about how to do approach people.
- Be aware of the playing field around you and how fair or useful it
  is.
- And in is your choice what kind of environment you make. You can
  shield your workers from stuff outside and make a good in-team
  dynamic (but consider that you can expose people some, so they can
  learn about the outside dynamic).

**I unexpectedly liked this chapter a lot, since we often have to deal
with others in the university and getting things from them.  This
chapter had a surprisingly good take, laid out in a way that makes
sense.  We should think more about how to get what we need, and (guess
what) it comes down to having a good vision and good communication to
others.  When others don't do what we want, we should start by
understanding them.  There is a good point about going to individuals
to ask for what you need, because more often than not the outcome of
meetings is already decided.  Talk to the individuals in the meeting
first.**

**We all need to get better at managing up: realizing when we need
something and asking for it in a useful way.  This can even be to our
customers, when we realize things aren't going OK.**

**In the end, it all becomes about using communication and personal
network well.**
