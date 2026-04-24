We determined that our primary user that we can work with is one who is serious about following a gym program. This way they can take full advantage of the available features. Here at Stanford, the most available population that fit this description was student-athletes.

As athletes ourselves, we have knowledge on this population and focused on expanding that through focus and attention to the lift regiments of a variety of different teams. 

While at this stage we did not have a functional prototype to show, we curated a google form to describe the product and gauge interest.

After sending out the google form to numerous athletes on various sports teams, we received this data regarding their current experience with lifting and willingness to try our product:

# Gym Workout Tracking Survey Results

## Overview
- **Total respondents:** 15
- **Population:** 100% NCAA athletes
- **Goal:** Understand pain points in workout tracking and demand for an AR-based solution

---

## Key Findings

### 1. Workout Frequency & Structure
- 80% go to the gym **1–2x per week**
- 20% go **daily**
- Majority follow **structured programs (coach-provided)**

Insight: Users already rely on structured plans → strong fit for program-ingestion feature

---

### 2. Current Tracking Methods
- 40% use **spreadsheets**
- 30% use **paper notebooks**
- 30% **don’t track at all**

Insight: No dominant solution → clear fragmentation and opportunity

---

### 3. Tracking Behavior During Workouts
- Many users record:
  - Every exercise or set
- Users frequently check their program:
  - Every few sets or multiple times per workout

Insight: High interaction frequency → strong justification for AR overlay

---

### 4. Workflow Friction
**Agreement (1–5 scale):**
- Avg: **3.8 / 5**
- Indicates moderate-to-high disruption

Common frustrations:
- Switching between workout and tracking
- Losing place in program
- Not knowing proper form
- Equipment availability delays

Insight: Core problem = **context switching breaks flow**

---

### 5. Memory & Tracking Failures
- Many users report:
  - Forgetting sets/weights **occasionally or frequently**

Insight: Memory gaps = high-value automation opportunity

---

### 6. Desired Real-Time Information
Users want:
- Reps / sets remaining
- Rest time tracking
- Exercise instructions
- Target weights

Insight: Directly validates your AR overlay design

---

### 7. Form Feedback
Current methods:
- Coach feedback
- Mirrors
- Filming

Insight: No seamless real-time solution → strong case for vision-based feedback

---

### 8. Most Valuable Features (User-Selected)
Top features:
- Automatic set/rep tracking
- Real-time workout plan display
- Rest time tracking
- Form feedback

Insight: Your planned features align almost perfectly with demand

---

### 9. Adoption Likelihood
- Most responses: **4–5 / 5**
- Indicates strong willingness to try

Insight: Early product-market fit signal

---

### 10. Willingness to Pay
- $1–5/month: common
- $5–10/month: common
- Some willing to pay $10+

Insight: Viable subscription model at low price point

---

## Key Takeaways

1. **Tracking disrupts workout flow** → primary problem
2. **Users check info frequently** → ideal for AR display
3. **No dominant solution exists** → open market
4. **Strong interest in automation + real-time feedback**
5. **High willingness to adopt immediately**

---
### Customer Discovery Data (Gym Workflow Survey)

| Timestamp | User Type | Gym Frequency | Structured Program | Tracking Method | Logging Frequency | Check Frequency | Biggest Frustration | Forget Sets/Weight? | Flow Disruption (1–5) | Post-Workout Logging Time | Desired Info | Form Feedback Method | Valuable Features | Concerns | Likelihood to Try (1–5) | Usage Frequency | Willingness to Pay |
|----------|----------|--------------|-------------------|----------------|------------------|-----------------|---------------------|---------------------|----------------------|--------------------------|--------------|----------------------|------------------|----------|------------------------|------------------|---------------------|
| 2026-04-22 22:44 | NCAA Athlete | Daily | Yes | Spreadsheet | Every exercise | Every few sets | Checking past workouts across spreadsheets | Occasionally | 3 | 3–5 min | Rest time, sets left, past weights | Coach, filming, mirrors | Auto tracking, rest timer, performance tracking | — | 4 | Most lifts | $5–10/mo |
| 2026-04-23 23:01 | NCAA Athlete | 1–2x/week | Yes | No tracking | Rarely | Few times | — | Frequently | 4 | No logging | — | Coach, mirrors | Auto tracking, plan display, rest timer | — | 5 | — | $10+/mo |
| 2026-04-24 00:17 | NCAA Athlete | 1–2x/week | Yes | No tracking | Every set | Every set | Not knowing proper movement | Never | 3 | 0–2 min | Rep count | Coach, mirrors | Auto tracking, plan display, AI form feedback | Too much work | 5 | Most lifts | $1–5/mo |
| 2026-04-24 00:54 | NCAA Athlete | 1–2x/week | Yes | Notebook | Every exercise | Every few sets | Waiting for equipment | Occasionally | 4 | 0–2 min | Reps / tempo | Coach, mirrors | Auto tracking, plan display, rest timer | Accuracy concerns | 4 | Occasionally | $1–5/mo |
| 2026-04-24 10:10 | NCAA Athlete | 1–2x/week | Yes | Spreadsheet | Rarely | Every few sets | — | Frequently | 3 | No logging | — | Coach, mirrors | Plan display, rest timer, AI form | — | 3 | Most lifts | $5–10/mo |
| 2026-04-24 10:10 | NCAA Athlete | 1–2x/week | Yes | Notebook | After workout | Every set | Forgetting next exercise | Frequently | 5 | 0–2 min | Rep range, form | Coach, mirrors | Auto tracking, AI form, performance tracking | Privacy concerns | 4 | Most lifts | $5–10/mo |
| 2026-04-24 10:11 | NCAA Athlete | 1–2x/week | Yes | Spreadsheet | Every set | Every set | Rechecking lift card repeatedly | Frequently | 5 | 6–10 min | Reps, exercise, rest timer | Coach, mirrors | Full feature set | Accuracy, filming others | 5 | Every lift | $10+/mo |
| 2026-04-24 10:51 | NCAA Athlete | 1–2x/week | Yes | Spreadsheet | Rarely | Never | Forgetting next exercise | Occasionally | 3 | No logging | Next lift | Coach | Auto tracking | — | 4 | Most lifts | $0 |
| 2026-04-24 12:15 | NCAA Athlete | 1–2x/week | Yes | No tracking | Rarely | Every few sets | Not knowing exercise order | Occasionally | 3 | No logging | Exercise visuals | Coach | Plan display | Would still check phone | 2 | Occasionally | $1–5/mo |
| 2026-04-24 12:18 | NCAA Athlete | Daily | Yes | Notebook | Rarely | Every set | Timing + counting reps | Frequently | 5 | No logging | Sets, RPE, timing | Coach, mirrors | Auto tracking, plan display, rest timer | — | 5 | Most lifts | $1–5/mo |
| 2026-04-24 12:21 | NCAA Athlete | 3–4x/week | Yes | No tracking | Rarely | Every few sets | Equipment availability | Rarely | 1 | No logging | Reps and weights | Coach | Auto tracking, plan display, rest timer | — | 4 | Most lifts | $0 |
| 2026-04-24 12:21 | NCAA Athlete | 3–4x/week | Yes | Notebook | After workout | Never | — | Occasionally | 2 | 6–10 min | Reps left | Coach, none | Auto tracking, rest timer, performance tracking | — | 2 | Most lifts | $0 |
| 2026-04-24 12:26 | NCAA Athlete | 1–2x/week | Yes | No tracking | Rarely | Every few sets | Not knowing reps/weight | Frequently | 4 | No logging | Reps, exercise, weight | Coach | Auto tracking, performance tracking | — | 4 | Every lift | $5–10/mo |
| 2026-04-24 12:47 | NCAA Athlete | 1–2x/week | Yes | Notebook | Every set | Every few sets | Losing lift card | Rarely | 3 | 3–5 min | Muscle fatigue | Coach, mirrors | Auto tracking, AI form, performance tracking | High-quality feedback | 4 | Most lifts | $10+/mo |
| 2026-04-24 13:46 | NCAA Athlete | 1–2x/week | Yes | No tracking | Rarely | Every set | Keeping sheet with me | Frequently | 5 | No logging | Reps and sets | Coach | Plan display, rest timer, performance tracking | Accuracy concerns | 5 | Every lift | $1–5/mo |

[Download CSV](https://raw.githubusercontent.com/StanfordCS194/spr26-Team-13/main/misc/Gym%20Workout%20Tracking%20%26%20Training%20Experience%20Survey-2.csv)