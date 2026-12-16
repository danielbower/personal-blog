---
layout: post
title: "One can of Seshy Back"
date: 2026-12-17
categories:
og: ""
---

I've always thought that the best digital products and services aim to develop the kind of trust that is akin to having a conversation with another human. With this in mind, screening is different from the vast majority of healthcare interactions because we start the conversation. The _patient_ doesn't come to us, we go to the _participant_.

We start those conversations because we want to improve the health outcomes for the person in question. Return your HPV kit, attend that appointment, complete a risk assessment, it might just find something before it gets serious.

This makes the conversation framing doubly important in my mind because if we aren't communicating clearly we create friction. And friction is paid for in terms of reduced uptake, and reduced uptake means worse health outcomes and no reduction in future demand.

# Drink Free Days

I experienced this friction recently when playing with [Drink Free Days](https://www.nhs.uk/better-health/drink-less/), the NHS-approved app for people looking to reduce how much they drink. I am (as you've probably guessed!) trying to drink less and was interested to see what apps were out there to help. The app has been around for nearly 10 years, and, from what I can see, has been a big success. It also has some nice features that are presumably backed up by good research. For example, a "pledge" to meet a goal and the need to specify days of the week when you won't drink, as the name would imply.

The friction occurs when you are reminded to log your alcohol consumption for the previous day. Individual spinners for volume and ABV, plus the need to choose what type of drink it was, make it quite a clunky process. The experience got me thinking about how a language model might speed things up, and so, with an evening to spare, I decided to make something myself.

# Booze tracker design history

_If you're not really interested in how I made [my booze tracker](/things/booze-tracker/) but are interested in my reflections on language models and form design, you might want to [skip ahead](#your-users-will-prefer-their-own-apps)._

I am a regular Claude user and figured that the scheduled tasks would work well as a daily reminder to log how much I'd drunk the day before. More importantly, by using Claude I can make use of the £20 a month worth of inference I am paying for, and the plan is for that to replace all the spinners once I have somewhere to store my drinking data. For that I decided to use [Supabase](https://supabase.com). Supabase lets you set up a PostgreSQL database for free and it comes with a [Model Context Protocol (MCP) connector](https://en.wikipedia.org/wiki/Model_Context_Protocol) to allow read/write access via Claude.

So with the db in place and the connector set up I can now do writes using Claude. Better still, because Claude understands the context of the data being tabulated I don't have to give it units each time, I can let it work out how many units were in the thing that I drank.

The Drink Free Days version of this is to tell Claude I had a "330ml can of 4.2% beer". Now this is still way faster than using the app, but it's not a huge leap forward. Claude can access the web, and its model is multi-modal, so I can tell it that I had "a can of Seshy Back" and with that it will search the web, find the [Glasshouse Beer](https://glasshousebeer.co.uk) website, work out that Seshy Back comes in 440ml cans, has a 3.4% ABV and from that calculate the units. I can also take a picture of the drink and let it process the image for the same values.

The last step was to tune the way Claude talks to me during each check-in. It started the way you might expect of a robot that's been asked to add a row to a database. But, when I asked it to act more like a coach, and to help me stay under the 14-unit guidance, it changed tone and started telling me how many more drinks I could have that week to stay on target. I also modified the scheduled task so that each Monday it asks me what my plans for the week are and can guide my drink allowances accordingly.

After running this for a few days I am pretty pleased with how the check-ins and data entry are working, however I am missing the dashboard view that you get with habit tracking/killing apps so I decided to put something together. For this I used my personal blog and [Charts.js](https://www.chartjs.org/). There is a streak counter (weeks at 14 units or under) and two other headline metrics. Plus a time series and table of all my booze consumption aggregated by day. It looks pretty cool, you just have to be comfortable with the whole world knowing how much you drink!

![My booze tracker, with streaks and weekly units](/assets/img/booze-tracker-dashboard.webp)

# "Your users will prefer their own apps"

At the always wonderful [Digital Prevention Services Portfolio](https://www.digital-prevention-services.nhs.uk/) (DPSP) Winter Event, Duncan Brown facilitated a great discussion about [the use of artificial intelligence in product teams](https://mechanicalsurvival.com/blog/friends-don-t-let-friends-use-ai-on-their-own/). One of his provocations was that users will "prefer their own apps" over yours, or, put another way, when faced with a long form, they might just send their personal AI agent to do the grunt work.

It would be hard for someone who spent an evening building their own booze tracker to argue against this. In fact, ensuring that personal agents can act on behalf of your service users should be akin to making something "mobile friendly" in the 2010s. But one of the best things about working in the public sector is that we are duty-bound to think about all users, and just like there are those who have resisted the smartphone wave ([and smartwatches](https://medium.com/@sarah-fisher/not-all-users-wear-smart-watches-on-digital-design-and-health-inequalities-f4357765dd2a)), there will be those who resist the AI wave too.

But unlike the smartphone wave, where the user was required to bring their own device, language models can be deployed by the team who designs the service, and in doing so, take advantage of the capabilities they provide. And so the future might not be as simple as a choice between a traditional web-based form and a personal agent, but include some hybrid patterns that combine both.

# A hybrid pattern

Consider a typical Government Digital Service (GDS)-style form, it will look something like this:

![A typical GDS-style form, from start to finish](/assets/img/form-flow-gds-style.webp)

Forms like this ask questions in the service's terms. Good research will lead us away from jargon and towards plain language, but we're still designing for some "average user" and that means making choices on behalf of everyone.

On reflection, the friction I felt with Drink Free Days wasn't really about the spinners, it was about having a conversation in the service's terms and not mine. It was the service that wanted a volume and an ABV value, when all I knew was that I'd had a can of Seshy Back. Working out the units was something the service could do. Knowing what I'd drunk was something only I could do. A language model can sit between these two positions, taking an answer in the user's terms and translating it into the service's. That, more than convenience, seems to me to be where the real opportunity lies.

So what if we super-powered a form with a language model? What new patterns might emerge from this hybrid?

* The model can have a goal it works towards alongside the user. That goal could even be tailored by the user as part of some introductory questions.
* Form inputs can widen to include images and voice as well as text.
* The primary language and conversational tone of the form could alter dynamically to suit the user.
* And all of these preferences could be stored in something like a `service_memory.md` file that is collated on the user's behalf and can be edited by them too.

From these ideas a new, but not entirely unfamiliar, form might emerge, something that looks a little like this:

![A hybrid form, where an AI works towards a goal using standard questions and a memory file](/assets/img/form-flow-ai-hybrid.webp)

In the case of my booze tracker the goal was pretty simple: establish how many units of alcohol Dan drank yesterday. But I see no reason why this couldn't be something much more complex. Establish how much tax Dan should pay, or calculate Dan's pack years based on "10 a day for a few years in my twenties and only on occasion since then".

# A conversation on their terms

At the same time these ideas pose a lot of questions too!

How do we ensure the model operates within a set of guardrails? How do we ensure that the user understands, and confirms the accuracy of, the information shared? How do we ensure the process comes to an end? How do we optimise a process that is different for everyone? How do we select the right model for these types of task? How do we manage the additional computing resources required? What happens if the service model and the user's model start talking to each other?!

These are all hard questions to answer. The sort of questions that might make us feel like the safe ground we occupy is starting to feel less steady. But they are also exciting questions. Questions which demand that we re-evaluate the subject (building forms!) that we have all become experts in over the past couple of decades.

And we do this because our job is to have conversations with users. Important, sometimes hard conversations, which we should conclude as swiftly as clarity allows, and in their terms rather than ours. Personal agents will give some users the chance to tilt this in their favour. It will be up to us to tilt it in everyone else's.
