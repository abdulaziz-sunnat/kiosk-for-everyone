# Kiosk for Everyone: a product case study

**Author:** Abdulaziz Sunnatillaev, former Customer Service Agent, Emirates Group ground handling (Sep 2025 - Sep 2026)
**Type:** product owner case study, written as a personal portfolio piece. All numbers are my own estimates from the check-in counters, not Emirates data.

![Clickable prototype: an Urdu-speaking passenger checks in, fixes an overweight bag and calls an agent](assets/kiosk-demo.gif)

*Clickable prototype of the solution (details in section 11). Concept work only: not affiliated with or endorsed by Emirates; all passengers and flights are made up.*

## 1. The problem
From what I saw on shift at DXB Terminal 3, roughly **half to 60% of passengers who start at the self check-in kiosk need an agent to finish.** The passengers who finish alone are mostly fluent English speakers who are comfortable with technology.

The kiosk offers about 5-6 languages (including English, Arabic, Chinese, Russian and Hindi), but many DXB passengers speak others, such as Urdu, Malayalam, Bengali, Tagalog or Persian. Others can't read well in any language, or rarely use touch screens.

**What happens next:** they give up, join the counter queue, and wait. Queues grow, agents spend time on tasks the kiosk should handle, and some passengers reach the counter too close to check-in closing.

## 2. Who it affects
| Person | Situation | What they need |
|---|---|---|
| Older passenger travelling alone | Speaks Malayalam, reads little English, rarely uses touch screens | To understand each step without reading |
| First-time flyer | Speaks Urdu, uses the phone mainly for calls | To know what to do next, and that help is coming |
| Family with an infant | Several passengers, several bags | Simple bag counting and tagging |
| Kiosk-area agent | Walks between kiosks and the queue | To know who is stuck and where, without guessing |
| Frequent flyer | Fluent, fast | Not to be slowed down by the new design |

## 3. Goal and how we measure it
**Goal:** more passengers finish check-in at the kiosk without help.

| Measure | Today (my estimate) | Target |
|---|---|---|
| **Unassisted completion rate** (main measure) | about 40-50% | 70% after release 3 |
| Completion gap between English and non-English sessions | large | halved |
| Agent assists per 100 kiosk sessions | high | down 40% |
| Average time at the kiosk | not known | measure first, then reduce |
| Counter queue waiting time at peak | long | shorter (measure first) |

**Guardrails** (must not get worse): document-check accuracy, wrongly tagged bags, frequent-flyer kiosk time.

## 4. The solution
1. **Picture-first screens.** Big, simple icons like a children's activity book: passport, suitcase, number of bags, seat, tag, scale. One action per screen. Almost no text.
2. **Automatic language.** After the passport scan, the kiosk switches to the passenger's likely language (from nationality or the booking) with a one-tap change. Add the most-spoken missing languages at DXB.
3. **Smart help button.** Calls the nearest agent to that kiosk. The agent's handheld shows exactly which step the passenger is stuck on.
4. **Stuck detection.** The kiosk notices when someone is stuck (long pause, pressing back again and again, repeated failed scans) and shows a short animation of the right move, or calls an agent.
5. **AI camera guidance (pilot).** The camera checks simple actions, such as a passport held the wrong way or a bag not on the scale, and shows the fix. It does not rely on speech, because accents and language level vary.
6. **Optional voice** in the chosen language, never required.
7. **Practise before the airport.** A 30-second video in the Emirates app showing the kiosk steps in the passenger's language.

## 5. User stories (main ones)
1. **As an** older passenger who can't read English, **I want** each step shown as a big picture, **so that** I can check in without reading.
   *Done when:* the passport scan, bag count and bag tag steps work with icons only; 8 of 10 test users who don't read English finish those steps alone.
2. **As a** passenger, **I want** the kiosk to switch to my language after my passport scan, **so that** I don't have to find the language button.
   *Done when:* the language is suggested within 1 second of the scan; it can be changed with one tap; an English choice is always visible.
3. **As a** stuck passenger, **I want** to press one help button and see that an agent is coming, **so that** I don't leave for the counter queue.
   *Done when:* the nearest agent gets an alert with the kiosk number and current step; the passenger sees "help is coming" with an estimated wait.
4. **As a** kiosk-area agent, **I want** to see which kiosks have stuck passengers and why, **so that** I can help the right person first.
   *Done when:* the handheld shows a live list sorted by waiting time, with the stuck step for each kiosk.
5. **As a** passenger who is stuck, **I want** the kiosk to notice and show me what to do, **so that** I don't have to ask.
   *Done when:* after 20 seconds without progress, or 3 backward steps, an animation of the correct action plays.
6. **As a** passenger with bags, **I want** to choose the number of bags by tapping suitcase pictures, **so that** I don't misunderstand bag questions.
   *Done when:* bag count is chosen from 0-5 suitcase icons; the passenger sees the bag allowance as pictures (fits / too heavy).
7. **As a** product owner, **I want** completion data by step and by language, **so that** we fix the biggest drop-offs first.
   *Done when:* a dashboard shows the completion rate, drop-off step and assist rate per language, updated daily.
8. **As a** passenger, **I want** a short video in my language before I fly, **so that** I know the kiosk steps before I arrive.
   *Done when:* the app shows the video 24 hours before departure for passengers who haven't checked in online.
9. **As a** privacy-conscious passenger, **I want** to know the camera only checks my actions and doesn't record me, **so that** I'm comfortable using it.
   *Done when:* a clear icon notice is shown; no video is stored; no face recognition; signed off by the data protection team.

## 6. Priority: WSJF (Weighted Shortest Job First)
WSJF = (business value + time criticality + risk reduction) / job size. Scores use the 1, 2, 3, 5, 8, 13 scale and are my own relative estimates.

| Feature | Value | Time | Risk | Size | **WSJF** |
|---|---|---|---|---|---|
| Completion dashboard by step and language | 5 | 8 | 8 | 3 | **7.0** |
| Smart help button + agent handheld view | 8 | 8 | 5 | 3 | **7.0** |
| Automatic language + missing top languages | 8 | 5 | 5 | 3 | **6.0** |
| Picture-first screens for the 3 hardest steps | 13 | 8 | 8 | 5 | **5.8** |
| Stuck detection from touch behaviour | 8 | 5 | 8 | 5 | **4.2** |
| Practice video in the app | 3 | 2 | 3 | 2 | **4.0** |
| Optional voice guidance | 5 | 3 | 3 | 5 | **2.2** |
| Picture-first for all remaining steps | 8 | 3 | 3 | 8 | **1.75** |
| AI camera guidance (pilot) | 5 | 2 | 3 | 13 | **0.8** |

**Why the dashboard comes first:** we can't prove the problem's size, or measure success, until we track completion by step and language. My 50-60% estimate needs confirming with real data.

**Why the icon redesign is split:** the full redesign is big (low WSJF). Doing the 3 hardest steps first (passport scan, bag count, bag tag) delivers most of the value early.

## 7. Release plan
| Release | What ships | What we expect |
|---|---|---|
| **1. Measure and help** | Completion dashboard, smart help button + agent view, automatic language | A real baseline; stuck passengers helped at the kiosk instead of the queue |
| **2. Fix the hardest steps** | Picture-first passport, bag count and bag tag steps; stuck detection; practice video | Biggest jump in unassisted completion |
| **3. Finish and pilot** | Picture-first for all steps, optional voice, AI camera pilot at 4 kiosks | Reach the 70% target; decide whether to roll out the camera |

**Later ideas (not in scope now):** a dedicated bag drop for passengers checked in online, and an urgent check-in lane for passengers close to check-in closing.

## 8. Risks and how to handle them
| Risk | Plan |
|---|---|
| Camera and privacy rules (UAE data protection) | Consent notice, no video stored, action detection only, data protection sign-off before the pilot |
| Some document checks legally need an agent (visas, certain destinations) | Don't try to remove them; send these passengers straight to a fast agent-assist point |
| Icons misunderstood across cultures | Test icons with real passengers from the top 10 language groups before release |
| Frequent flyers slowed down | Keep an "expert mode" with the current fast flow |
| My numbers are estimates | Release 1 measures the real baseline before larger investment |

## 9. What I'd check first
1. Real completion and drop-off data per step and language.
2. Watch 20-30 kiosk sessions at peak and note where people stop.
3. Ask kiosk-area agents for the top 3 reasons they get called.
4. Confirm with the regulatory team which document checks must stay with an agent.

## 10. The backlog in Jira
The user stories are set up in a Jira Scrum project, grouped under one epic per feature, with story points, priorities and the Release 1 sprint started.

![Jira backlog: Release 1 sprint and backlog](assets/jira-backlog.jpg)

## 11. Clickable prototype
I built a clickable prototype to test the flow before writing any requirements for developers. It covers user stories 1-7:

- **Picture-first screens (story 1):** passport, bags, scale, seat and tag are big pictures with a few words; a green tick moves on.
- **Automatic language (story 2):** after the passport scan the kiosk suggests the passenger's language (Urdu for a Pakistani passport) and switches to right-to-left.
- **Help button and agent handheld (stories 3 and 4):** one tap shows "help is coming"; the agent's handheld lists the kiosk, the step and the language, sorted by waiting time.
- **Stuck detection (story 5):** after 10 seconds with no progress, a pointing hand shows the right button and the agent gets a "stuck" alert.
- **Bags as pictures (story 6):** an overweight bag (27 kg) shows "too heavy" and how to fix it, instead of sending the passenger to the queue.
- **Session log (story 7):** every step, help request and the final "finished without help" result is logged, the data behind the completion dashboard.

Four demo passengers: an Urdu-speaking first-time traveller, a Hindi-speaking family traveller, an Arabic-speaking older passenger and an English-speaking frequent flyer with no bags (who gets through fastest).

| Language suggested from the passport | Overweight bag, with the fix shown |
|---|---|
| ![Language screen](assets/proto-1-language.png) | ![Too heavy screen](assets/proto-2-too-heavy.png) |
| **Help pressed: alert on the agent handheld** | **Boarding pass and belt number** |
| ![Help and agent handheld](assets/proto-3-help-agent.png) | ![Boarding pass](assets/proto-4-boarding-pass.png) |

*Built with Base44. Concept prototype, not connected to any airline system.*

## 12. Business case: is it worth it?
**All numbers below are my own assumptions, not airline data.** They show how I would size the value; Release 1 replaces them with real figures.

**Assumptions:** 8,000 kiosk sessions a day in one terminal; 50% need an agent today; each assist takes an agent about 2.5 minutes; an agent hour costs about AED 60 all-in; the full build (releases 1-3) costs about AED 2 million.

| | Today | After release 3 (target) |
|---|---|---|
| Sessions needing an agent | 4,000 a day (50%) | 2,400 a day (30%) |
| Agent time spent on kiosk help | about 167 hours a day | about 100 hours a day |
| **Agent time freed** | | **about 67 hours a day, about 8 full 8-hour shifts** |

| Value | Per year (estimate) | How |
|---|---|---|
| Agent time freed | about AED 1.5 million | 67 h × 365 days × AED 60. Agents move to counters and peak queues; no one loses a job |
| Extra sales at the kiosk | about AED 0.9 million | 1,600 more passengers a day finish at the kiosk and see paid extras (better seat, extra bag weight); if 2% buy at about AED 75 |
| **Total** | **about AED 2.4 million** | |
| **Payback** | **about 10 months** | AED 2 million build ÷ AED 2.4 million a year |

**If I'm too optimistic:** if agent help drops by only 20% instead of 40%, the yearly value halves to about AED 1.2 million and the build still pays back in under 2 years.

**Value that isn't in the money figure:** shorter counter queues at peak, fewer passengers reaching the counter after check-in closes, and a better experience for the passengers who struggle most.

**What would change the decision:** if the Release 1 dashboard shows far fewer kiosk sessions or far fewer assists than I assumed, I would stop after Release 2 (the cheaper, high-value steps) and drop the AI camera pilot.
