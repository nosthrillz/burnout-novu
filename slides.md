---
theme: default
title: "Burnout Explained for Devs"
info: "Why Your Brain is Not a Server: Identifying the signs before the system crashes."
drawings:
  persist: false
transition: slide-left
---

<div class="flex flex-col justify-center h-full">

<div
  v-motion
  :initial="{ opacity: 0, y: -20 }"
  :enter="{ opacity: 1, y: 0, transition: { duration: 600 } }"
>

# Burnout

</div>

<div
  v-motion
  :initial="{ opacity: 0 }"
  :enter="{ opacity: 1, transition: { delay: 900, duration: 600 } }"
  class="-mt-4"
>
<p class="text-xl !text-gray-400">Identifying the signs before the system crashes.</p>
</div>

<div
  v-motion
  :initial="{ opacity: 0 }"
  :enter="{ opacity: 1, transition: { delay: 1500, duration: 600 } }"
class="mt-8"
>
<p class="text-xl !text-gray-400"><strong>Bogdan Ilie</strong> - mildly burnt out</p>
</div>

</div>

<!--
10 years ago, I had never met anyone personally who had to deal with burnout. I only heard about it. During COVID, and especially after, I started hearing a lot more about it, and encountering many more people who have actually experienced it. This talk is about what I learned — the hard way.
-->

---
transition: fade
---

# 10 Years Ago vs. Today

<div class="flex gap-8 mt-6">

<div class="flex-1">
<v-clicks>

- Burnout = 100-hour work week
- Post-COVID, it became a tech-epidemic in tech
- **83%** of software developers suffer from workplace burnout
- **81%** say the pandemic made it worse
- Google Trends: searches for "developer burnout" up **50%+ since 2020**

</v-clicks>
</div>

<div
  v-click="3"
  v-motion
  :initial="{ opacity: 0, scale: 0.8 }"
  :enter="{ opacity: 1, scale: 1, transition: { duration: 400 } }"
  class="flex flex-col items-center justify-center w-48"
>
<p class="text-7xl font-black !text-orange-400">83%</p>
<p class="text-sm mt-2 !text-gray-400 text-center">of developers report burnout</p>
</div>

</div>

<!--
I used to think burnout happened to investment bankers
[CLICK] pulling 100-hour weeks. I was wrong.
[CLICK] Post-COVID, it exploded. According to a 2023 Haystack survey,
[CLICK] 83% of software developers suffer from workplace burnout.
[CLICK] 81% said the pandemic made it worse. The main drivers are high workload at 47%, inefficient processes at 31%, and unclear targets at 29%.
[CLICK] This is now the industry default.
-->

---

# The mechanics of stress

<p class="text-xl mt-1 !text-gray-500">The Yerkes-Dodson curve</p>

<div class="flex gap-8 mt-4">

<div
  v-click
  v-motion
  :initial="{ opacity: 0, scale: 0.95 }"
  :enter="{ opacity: 1, scale: 1, transition: { duration: 500 } }"
  class="flex-1"
>
<img src="/curve.png" class="rounded shadow-lg w-full object-contain" />
</div>

<div class="flex-1 flex flex-col justify-center">
<v-clicks>

- **Bored → Comfort:** Low pressure, low output. Hard to get started.
- **Comfort → Stretch:** The ideal zone. Flow state lives here.
- **Strain → Burnout:** Performance collapses. Cognitive narrowing.
- **Zone of Delusion:** You *think* you're still performing. You're not.

</v-clicks>
</div>

</div>

<!--
Stress is not inherently bad. It's an evolutionary trait — a survival mechanism.
[CLICK] Look at this curve. On the left you have 
[CLICK] Bored and Comfort -- low pressure, low output. You can't even get started. Then we have the ideal zone
[CLICK] This is where flow state is. Peak performance happens when there's a combination of High challenge and high skill. Hours simply disappear. But if you push past that,
[CLICK] you start going into unsustainable levels. And being tired also means, you're in the
[CLICK] "Zone of Delusion." That's where you *think* you're still performing at your peak, but you're actually already on the decline. That's the most dangerous spot, because you don't know you're in it.
-->

---
transition: fade
---

# My first encounters

<div class="mt-8">
<v-clicks>

- Didn't like writing, but was good at it. 
- Google: Complexity made the job much, much harder
- Under-leveled. Performance = # deliverables, not impact
- Started dreading every day
- Burnout is context dependent
- And it's not just about work

</v-clicks>
</div>

<!--
Many of you know I used to be a tech writer before switching to dev.
[CLICK] I was good at it, but I loved all adjacent skills - information architecture, design, UX - and not the writing part. The last step of this career was at Google.
[CLICK] Suddenly the space was so complex that the job itself became much harder. I was hired below my level
[CLICK] My performance was being assessed by number of deliverables, while my manager said I should be managing teams and larger projects at that point.
[CLICK] So I found myself very unhappy, starting to dread every day. Overlapping with COVID, I didn't look into it further at the time. But looking back, this was the first lesson:
[CLICK] burnout isn't always about too much work. It's context dependent.
[CLICK] And it's not just work. It can be carer's burnout too. It's whatever consumes all your resources
-->

---

# When Flow turns into fire

<div class="mt-8">
<v-clicks>

- Joined jkweb. Loved it. Couldn't wait to get to work every morning
- Then came SJMW: high challenge, deep flow state
- Logging **8-10 hours** of strictly focused development work per day
- 100% CPU usage with no cycles left for background processes
- **I loved it, so I didn't see the cliff**

</v-clicks>
</div>

<!--
In 2022 I joined jkweb.
[CLICK] And I was over the moon. I remember coming in before 7am, leaving in the afternoon, and disconnecting from work. After leaving, I couldn't wait to get back the next morning. Then
[CLICK] SJMW started. There were features I struggled with for several weeks. It needed to be done ASAP, so I worked overtime. But I enjoyed every moment — high challenge, deep flow state. The thing is,
[CLICK] I was logging 8-10 hours of strictly development work. Not 8 hours with some debugging, communicating, or doing other things — 100% focused problem solving.
[CLICK] My quote unquote CPU was running at 100%. No cycles left for garbage collection, for background processes, for anything else.
[CLICK] And because I loved the work, I didn't see the cliff. That's the trap — passion made me blind to what was happening.
-->

---
transition: fade
---

# The warning signs

<div class="mt-6">
<v-clicks>

- **Stage 1:** Getting home cognitively depleted. Staring into a void. Runaway train of thoughts.
- **Stage 2:** Falling asleep fine, but waking up during the night. Thoughts come barging in.
- **Stage 3:** Less than 4 hours of sleep per night, for days on end.

</v-clicks>
</div>

<div v-click class="callout callout-red mt-6">

**"Drunk dev":**
Sleeping 4-5h/night for a week = cognitive impairment <=> **0.05% BAC**.
After 24h awake, it's **0.10%** == legally drunk.

</div>

<!--
First few weeks of crunch, everything was fine. I'd get home tired, have dinner, spend time with my wife, fall asleep within 2 minutes. Then this shifted.
[CLICK] I'd get home so cognitively depleted that I didn't want to talk anymore. Just staring into a void, with what I can only describe as a runaway train of thoughts. Thoughts running around my head, and I couldn't capture any of them. But I'd still fall asleep. I guess it's fine... Then
[CLICK] this shifted into falling asleep but waking up a lot during the night. The thoughts would come barging in, keeping me awake for hours. And then
[CLICK] it got worse — less than 4 hours a night, for days on end. It doesn't take more than several days of that to feel like an absolute wreck.
[CLICK] A study from the University of New South Wales found that sleeping 4-5 hours a night for a week makes you cognitively equivalent to being at 0.05% blood alcohol. After 24 hours awake, it's 0.10% — legally considered coding drunk
-->

---

# Restart --force

<div class="mt-6">
<v-clicks>

- "It's just this period, until we go live. My team needs me."
- My wife insisted I see a doctor
- **"Stop now, or you'll be in a clinic for months."**
- Felt like I was letting down the team
- Took time off. No devices.

</v-clicks>
</div>

<div v-click class="callout callout-green mt-6">

Resting heart rate dropped **90 bpm** to **65 bpm**. Almost 50% drop.

</div>

<!--
I thought I was fine. I kept telling myself
[CLICK] "it's just this period, until we go live. My team needs me." Luckily, 
[CLICK] my wife insisted I see a doctor. And they didn't sugarcoat it:
[CLICK] "Stop now, or you'll be in a clinic for months." That's a hard thing to hear.
[CLICK] The hardest part was feeling like I was letting the team down. Just the week before release and I'm taking off because of my stupid brain and stupid body not keeping up? But I took the advice.
[CLICK] No laptop, no Slack, no phone. We went to Italy. I sat outside in the sun, or painting and drawing. Best part was
[CLICK] getting an alert on my phone: My resting heart rate had dropped from 90 bpm down to 60-65. As a rational dude, this was the strongest signal I could get. Not just a feeling, but actual evidence of a "disconnect".
-->

---
transition: fade
---

# The architecture of recovery

<div
  v-click
  v-motion
  :initial="{ opacity: 0, y: 10 }"
  :enter="{ opacity: 1, y: 0, transition: { duration: 500 } }"
  class="mt-6"
>

| | Early Intervention | Full Crash |
|---|---|---|
| **Recovery** | 1-3 weeks | 6-18 months |
| **Action** | Scale down, disconnect | System offline |
| **Prognosis** | Full recovery likely | May never fully recover |

</div>

<div class="flex gap-6 mt-4">

<div
  v-click
  v-motion
  :initial="{ opacity: 0, x: -10 }"
  :enter="{ opacity: 1, x: 0, transition: { duration: 400 } }"
  class="flex-1 flex gap-2"
>
  <div class="flex-1 rounded p-1 bg-orange-500 bg-opacity-10 border border-orange-500 border-opacity-20 text-center">
    <p class="text-xs font-bold !text-orange-400 uppercase tracking-wider">Week 1</p>
    <p class="text-sm mt-1">Decompress</p>
  </div>
  <div class="flex-1 rounded p-1 bg-yellow-500 bg-opacity-10 border border-yellow-500 border-opacity-20 text-center">
    <p class="text-xs font-bold !text-yellow-400 uppercase tracking-wider">Week 2</p>
    <p class="text-sm mt-1">Deep Relax</p>
  </div>
  <div class="flex-1 rounded p-1 bg-green-500 bg-opacity-10 border border-green-500 border-opacity-20 text-center">
    <p class="text-xs font-bold !text-green-400 uppercase tracking-wider">Week 3</p>
    <p class="text-sm mt-1">Full Recovery</p>
  </div>
</div>

</div>

<div class="mt-4">
<v-clicks>

- It takes **~8 days** for stress hormones to level out in a new environment
- Checking work for **30 min/day** on vacation nullifies the recovery
- Vacation benefits fade within **3-4 weeks** of returning

</v-clicks>
</div>

<!--
The recovery timeline depends entirely on when you catch it.
[CLICK] Look at this table — early intervention means 1 to 3 weeks of total rest. A full crash - 6 to 18 months. And some people never return to their previous level. I've seen this secondhand with half a year without resolution. I don't wish it on anyone. Psychologists recommend what they call
[CLICK] the 3-Week Rule. Week 1 you decompress — your body is still running on adrenaline. Week 2 is deep relaxation — the "wired but tired" finally fades. Week 3 is where curiosity returns. The research shows it takes
[CLICK] about 8 days just for stress hormones to level out in a new environment. And critically,
[CLICK] spending just 30 minutes a day checking emails or Slack during vacation nullifies the recovery. If you check Slack on the beach, you're just working in a bathing suit. And even if you do everything right,
[CLICK] vacation benefits typically fade within 3-4 weeks of returning. A vacation is a patch, not a fix. You need to change the system.
-->

---

# Provisioning resources

<div class="mt-8">
<v-clicks>

- **Load Balancing:** high-cognitive work / low-cognitive fun (creative hobbies, drawing, music)
- **Circuit Breaker:** You can't force it back without a reset.
- **Monitoring:** Be vocal about your "latency."
- **The 80% Rule:** Don't operate at 100% capacity. Leave buffer
- **Auto-scaling:** Take the rest. Fully disconnect. No Slack on the beach.

</v-clicks>
</div>

<!--
So how do we prevent this? Think like a system architect.
[CLICK] mix high-cognitive tasks with low-cognitive ones. If I have an intense work day, I take the evening completely off from devices — drawing, playing piano, guitar. Whatever reduces cognitive load.
[CLICK] burnout IS the biological circuit breaker. When load exceeds your threshold, it trips. That's your system protecting you from permanent damage. You can't force it back without a proper reset.
[CLICK] Monitoring: I'm much more vocal now about when stress ramps up. If you aren't sleeping, your health checks are failing. Say something.
[CLICK] The 80% rule: don't operate at full capacity. Leave buffer for the unexpected — the thundering herd of bugs, the production incidents.
[CLICK] And auto-scaling: take those 3 weeks. Fully disconnect. No Slack on the beach. Your system needs it.
-->

---
transition: fade
---

# The red flags

<div class="mt-6 grid grid-cols-3 px-4 gap-2">
<v-clicks>

<div class="p-5 border rounded-lg text-center">Cognitive depletion</div>
<div class="p-5 border rounded-lg text-center">Sleep disruption</div>
<div class="p-5 border rounded-lg text-center">Social withdrawal</div>
<div class="p-5 border rounded-lg text-center">Decision paralysis</div>
<div class="p-5 border rounded-lg text-center">"Wired, but tired"</div>

</v-clicks>
</div>

<div v-click class="callout callout-yellow mt-10">

If you hit **insomnia**, you have to make changes fast. More than a week of bad sleep is absolutely detrimental.

</div>

<!--
Here's what I feel are red flags
[CLICK] Getting home overstimulated, and staring into the void, unable to hold a conversation.
[CLICK] Sleep disruption, especially waking up with racing thoughts. This is the big one.
[CLICK] Less energy for socializing. Loneliness is the hardest part? This is lonely while crowded.
[CLICK] You can't even choose lunch options.
[CLICK] And starting with ok energy, but already tired at lunch and unable to sleep at night.
[CLICK] Once you hit insomnia, you need to make changes fast. 6 hours of sleep for 10 consecutive days makes you cognitively equivalent to being legally drunk. More than a week of bad sleep is not sustainable. Act on it.
-->

---
layout: center
transition: fade
---

<div class="text-center">

<div
  v-motion
  :initial="{ opacity: 0, y: -10 }"
  :enter="{ opacity: 1, y: 0, transition: { duration: 800 } }"
>
<p class="text-3xl font-bold leading-relaxed">A crashed server can be rebooted in seconds.</p>
</div>

<div
  v-click
  v-motion
  :initial="{ opacity: 0, y: 10 }"
  :enter="{ opacity: 1, y: 0, transition: { duration: 800 } }"
  class="mt-8"
>
<p class="text-3xl font-bold leading-relaxed !text-orange-400">A crashed developer takes up to a year.</p>
</div>

<div
  v-motion
  v-click
  :initial="{ opacity: 0 }"
  :enter="{ opacity: 1, transition: { duration: 600 } }"
  class="mt-8"
>
<p class="text-2xl !text-gray-400">Manage your resources...</p>
</div>

<div
  v-motion
  v-click
  :initial="{ opacity: 0 }"
  :enter="{ opacity: 1, transition: { duration: 600 } }"
  class="mt-20"
>
<p class="text-4xl text-yellow font-bold text-gray-500">Go for a walk without your phone today.</p>
</div>

</div>

<!--
I want to leave you with this. We are marathon runners in a culture that rewards sprinting. A crashed server can be rebooted in seconds. A crashed developer takes a year. I didn't fully recover right away. I returned and was able to continue working, but I had lost motivation. I got lucky — I caught it relatively early, thanks to my wife and a good doctor. Some people aren't that lucky. Protect yourselves. Monitor your logs. Trip your own circuit breaker before the system does it for you. And today — go for a walk without your phone. Thank you.
-->
