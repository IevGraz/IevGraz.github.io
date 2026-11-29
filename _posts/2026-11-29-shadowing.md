---
title:  "Shadowing, take two: less text, more building"
---

Recently, three 10th graders shadowed me via [seseliavimas.lt](https://seseliavimas.lt/). It was my second attempt at this, with very different results from the first one. While the excitement is still fresh, I decided to reflect on both experiences and what I did differently this year.

## Last year: a bit of a disappointment

Last year, Vinted invited its women in tech roles to join a shadowing initiative: school girls spend time with us at work to see what tech jobs look like and maybe get inspired to study something similar. It sounded close to my heart, so I signed up without a second thought. The experience itself, though, left me a bit disappointed with myself.

I had pictured it going perfectly. The girls would be excited about the SRE role, they would have lots of questions, and we would discuss them eagerly. However, right at the start, they mentioned that this position wasn't their first choice, as they were thinking about studying medicine. That was fair, but it threw me off. I had also put together a presentation about my job, what it looks like day to day, and my career path, but I hadn't rehearsed it. I ran out of things to say in half an hour, out of the 2 hours we had together.

We filled the rest of the time with general conversation: what they planned to study, and whether some jobs were meant for boys or for girls. To my surprise, they didn't think so at all, and even turned the question around, asking me what the split should be. Still, most of it felt like fishing for topics, and it would take a year and some honest feedback to understand what had gone wrong.

## Saying yes again

Since I was part of the initiative last year, I got invited to participate again. My first reaction was a bit of a 'nonononono'. At the same time, I did think the initiative was meaningful. This year I would have time to prepare better, and one bad experience shouldn't decide what I think of the programme or of myself. I took a deep breath and said yes, determined to do it differently this time.

## Inspiration from Kibirkštys

This year, the shadowing initiative wasn't the only thing I took part in. I've also been talking with some of the women behind [kibirkstys.lt](https://kibirkstys.lt/), and went along with them to [Delfi geriausia ever pamokų diena](https://gepd.delfi.lt/) to introduce the programme to girls there. While preparing, I learned more about the vision of Kibirkštys: tech should be shown to girls in a warm, fun way - not forced on anyone, just offered as something that might spark their curiosity.

This gave me a lot of inspiration for the shadowing day, and helped with the doubts I had last year about whether any of it is even useful. I can simply look for what is fun and exciting about my job and share it. Whether the girls end up choosing tech isn't something I need to get attached to.

## Honest feedback from AI

With that in mind, I dug out my slides from last year. It was a good chance to look back at how I had approached the session. I'm always looking for new ways to use AI at work, so I asked it for feedback. I gave it the programme requirements and the slides, and mentioned that the girls would be in 10th grade.

People often complain that AI just agrees with them, but this time it bluntly said the slides weren't suitable for such young teens, and that half of them, the ones with the most technical detail, had to go. That stung, because even last year's version wasn't enough for 2 hours, and this year the organisers had given me a 3.5-hour slot to fill with fewer slides.

## Less text, more talking

I started reworking the slides, trying to salvage as much as I could to save time. After spending the better part of a day on it, I showed the result to my husband, Vytautas. He was just as honest as AI: there was way too much text on the slides. Which, of course, was true. The text was my safety net - basically my speaker notes, just on the slide for everyone to see.

During his PhD, Vytautas gave presentations quite often, and he had a whole system worked out. It boils down to three rules:
- Avoid text on the slides. The audience ends up switching between reading and listening, and does neither well
- Aim for about 2 minutes of talking per slide - constant slide switching and animations are distracting
- To prepare, write down what you want to say for each slide. Then read it out loud to check the timing

I still remembered how uncomfortable it was to run out of things to say last year, so I decided to give his system a try. That meant a lot more slide editing. Here is one slide, before and after:

![Last year's text-heavy slide about Vinted engineering teams](/assets/images/shadowing_teams_slide_old.png){: width="49%" }![This year's reworked slide about Vinted engineering teams](/assets/images/shadowing_teams_slide_new.png){: width="49%" }

AI also helped with the slides themselves - making sure they used consistent colors and font sizes. Once I had written my notes, it estimated how long the talking would take and whether that matched my agenda. It also copied my notes from Google Docs into the speaker notes. It saved me a lot of time and tedious clicking!

## Fun facts and questions

Last year's girls had no particular interest in SRE, and there was no reason to expect this year would be different. In the spirit of Kibirkštys, I decided to start with tech more broadly: what kinds of roles there are, which ones are more visual, and which are more technical. When it came to my work, I tried to keep the jargon out and look for fun stuff. For example, every time you click something on Vinted, a request travels between your city and Amsterdam, and you don't even notice it. When I talked about daily communication and Slack, I showed the #catz and #dogs channels. 

Last year, I think I just did a complete monologue for the 30-40 minutes. This year, for most of the slides I looked for ways to start them with a question:
- What do they think the internet really is? 
- How do they imagine a data center?
- Do they know what a server is? 

The idea was to turn a lecture into a conversation, and to give the girls a reason to speak up from the very first slide.

## Building an incident simulator

While working on the slides, I realised how much had changed in a single year. The previous shadowing session happened on 17 November 2025. A week later, on 24 November 2025, Claude Opus 4.5 came out. People say this was the model that changed everything, as it was finally good enough to rely on. Last year, building something live with a group of teenagers wouldn't have been realistic. This year, it seemed worth a try.

![Timeline from the 2025 shadowing day, through the Claude Opus 4.5 release a week later, to the 2026 shadowing day](/assets/images/shadowing_ai_timeline.png){: width="70%" }

I decided to dedicate at least half of the session to building something together with the girls and AI - to show them how easy it is, and to let them take part instead of just listening. This isn't how I normally use AI, so I wasn't sure it would work and needed a way to test it first. I made a simple app for my presentation: an incident simulator. Being on call and solving incidents is one of the most important parts of the SRE role, and I wanted the girls to experience it.

Claude Opus delivered. In about half an hour, I had an HTML-only app that simulated getting a PagerDuty call. The girls had to:
- accept the call
- create an incident
- decide on the appropriate priority level, based on the information given
- dig through logs and metrics to find out what happened

I based it loosely on a real incident. It was very primitive, but still better than simply listening to me yap. I published it as a Claude artifact, so they could solve it individually on their phones.

Last year, on-call was a single slide of bullet points and on-call reports. This year, it started with the girls' phones ringing on a Sunday evening:

![Last year's slide about being on call](/assets/images/shadowing_on_call_slide.jpg){: width="73.6%" }![The simulator's opening screen: a PagerDuty call on a Sunday evening](/assets/images/shadowing_on_call_phone_new.png){: width="24.25%" }

If I could build this in half an hour on my own, building something together with the girls in an hour and a half seemed doable.

## How it went

This year's experience was completely different from last year's, and I came out of it in a great mood.

It helped that, unlike last year, this group was interested in tech from the start. The girls were considering studying IT or other kinds of engineering, and said SRE seemed the most interesting of all the roles in the programme.

The timing worked too. I hadn't really rehearsed, but AI's estimate based on my notes turned out about right: with breaks, we spent roughly half of the 3.5 hours on the presentation and the other half building together with AI, with no awkward fishing for topics this time.

The presentation itself probably went just a little better than before - I still noticed their eyes glaze over from time to time. The incident simulator didn't get much of a reaction either. It worked, and they got through the whole scenario, but that was about it. The building session, on the other hand, was a hit. 

My initial plan was for them to come up with ideas for something to build. They were shy at first, though, so we asked Claude for a list of options. They picked 'an app to help you choose outfits based on the weather forecast'. Claude generated an HTML-only prototype, I shared it with them via artifacts, and they tested it and discussed what was working incorrectly and what was missing. 

I got them to note down requirements on the whiteboard, like which temperatures match which season. This really got the discussion going. It was so rewarding to see them this involved. 

This is what we got to in a bit more than an hour:

![Weather-based outfit picker app: what to wear today](/assets/images/shadowing_outfit_app.png){: width="70%" }

If I get to do this next year, I'll dedicate more time to this part and maybe come prepared with more ideas and talking points to keep the conversation flowing.

## Final thoughts

I'm really happy that I convinced myself to give this another chance. The changes weren't big on their own: less text on the slides, notes written in advance, questions instead of a monologue, and something to build together. Combined, they turned an awkward two hours into a session I'm still excited about.

Last year I left disappointed with myself. This year I left energised, both from seeing the girls engage with tech and from proving to myself that changing how I approach something can actually change the outcome. Whether any of the girls end up in tech is their choice, and I'm glad I got to show them the fun parts.
