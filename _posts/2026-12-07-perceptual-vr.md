---
layout: post
title: "Week 2 – Perceptual VR: Beyond Vision"
date: 2026-12-07 09:30:00 +0100
categories: lecture
---

**Class Homework 2: Perceptual VR**

Most VR experiences are built for two senses: we see the virtual world and we hear it. But in real life, presence comes from the whole body: we feel the wind and the sun, we smell the place we are in, we touch the objects we pick up. For this homework I chose two papers that bring other senses into VR in two very different ways:

- **Season Traveller** *adds real physical stimuli*: smell, wind and heat.
- **Haptic Retargeting** *tricks the brain*: one real object gives the feeling of touching many virtual objects.

---

## Paper 1: Season Traveller

> **Season Traveller: Multisensory Narration for Enhancing the Virtual Reality Experience**
> Nimesha Ranasinghe, Pravar Jain, Nguyen Thi Ngoc Tram, Koon Chuan Raymond Koh, David Tolley, Shienny Karwita, Lin Lien-Ya, Yan Liangkun, Kala Shamaiah, Chow Eason Wai Tung, Ching Chiuan Yen, Ellen Yi-Luen Do.
> ACM CHI 2018. [doi.org/10.1145/3173574.3174151](https://doi.org/10.1145/3173574.3174151)

### The experience

Season Traveller is a short VR story: the user travels through the **four seasons** of a fantasy world. Each season comes with its own smell, its own wind and its own temperature, so the user does not only *see* that it is summer, they *feel* the warm air and *smell* lemon.

![Season Traveller hardware and the stimuli used for each season](/assets/images/season-traveller.svg)

### Senses involved

| Sense | How it is produced |
|---|---|
| **Smell** (olfaction) | Micro air-pumps release scents near the nose |
| **Wind** (touch on the face) | Small fans mounted under the headset |
| **Temperature** (thermoception) | A Peltier element on the back of the neck that can heat or cool |
| Vision and hearing | Standard VR content on a Samsung Gear VR headset |

All modules are controlled wirelessly over Bluetooth and synchronised with the story.

An interesting detail is how they **chose the smells**. Instead of guessing, they first asked 27 people which smell they associate with each season. This gave jasmine for spring, lemon for summer, cinnamon for autumn and mint for winter.

### The study

The authors compared five versions of the same experience:

1. **VR**: audio and visuals only
2. **VR + Wind**
3. **VR + Thermal**
4. **VR + Olfactory** (smell)
5. **Season Traveller**: all stimuli together

They measured presence with questionnaires, and also with **physiological signals**: electrodermal activity (skin conductance) and heart rate. These signals show how the body reacts, not just what people say.

### Main findings

- Adding **any single** extra sense already improved the sense of presence compared with audio-visual VR.
- **Combining** smell, wind and temperature improved presence even further.
- Among the three, **smell** had the strongest effect on presence.

### Why the authors added these senses

The idea behind the paper is that real-world experiences are multisensory, while VR is mostly audio-visual, so something is always "missing". Smell, wind and temperature are good candidates because they are **ambient**: they describe the environment as a whole rather than a single object. They also do not require the user to do anything; they simply make the place more believable. Smell is particularly interesting because it is strongly linked to memory and emotion.

---

## Paper 2: Haptic Retargeting

> **Haptic Retargeting: Dynamic Repurposing of Passive Haptics for Enhanced Virtual Reality Experiences**
> Mahdi Azmandian, Mark Hancock, Hrvoje Benko, Eyal Ofek, Andrew D. Wilson.
> ACM CHI 2016 (Microsoft Research). [doi.org/10.1145/2858036.2858226](https://doi.org/10.1145/2858036.2858226)

### The problem

When you reach for an object in VR, your hand goes **through** it, and the illusion breaks. A known solution is **passive haptics**: placing real objects (props) where the virtual objects are, so you can actually touch them. The problem is that you need *one real prop for every virtual object*, in exactly the right place, which does not scale.

### The idea: hacking perception

When vision and touch disagree, **the brain tends to trust vision**. The authors use this to make **one single real cube** feel like **many different virtual cubes**. When the user reaches for a virtual cube, the system subtly changes what they see so that their real hand ends up on the real cube, without them noticing.

![Haptic Retargeting: the user reaches for one of three virtual cubes, but always touches the same real cube](/assets/images/haptic-retargeting.svg)

They propose three techniques:

| Technique | What is changed | How |
|---|---|---|
| **Body warping** | The virtual hand and arm | The rendered hand is shifted progressively during the reach, so it meets the virtual cube exactly when the real hand meets the real cube |
| **World warping** | The whole virtual world | The world is slowly rotated while the user turns their head, like in redirected walking, so the virtual cube moves onto the real one |
| **Hybrid warping** | Both | Half of the correction comes from the world, half from the body, so each change stays small and harder to notice |

In the "1 for 3" demo, users see three cubes on the desk before putting on the headset. Two are then secretly removed. Users touch "three different cubes", and only realise when they take off the headset that they touched the same one every time.

### Senses involved

- **Touch** (passive haptics): the user really feels a cube in their hand.
- **Proprioception**: the sense of where our body parts are. This is the sense that is "fooled", since the hand is not where the user thinks it is.
- **Vision**, which dominates the other two.

### The study

- **20 participants**, seated at a desk, wearing an Oculus Rift DK2. The body was tracked with a Kinect v2 and the application was built in **Unity**.
- Task: a block-stacking game, similar to Minecraft, using a real 5 cm cube.
- Four conditions: a **wand** controller with no touch (the usual VR method), **body**, **world** and **hybrid** warping.
- Measures: the Witmer & Singer presence questionnaire, and the recorded path of the hand.

### Main findings

- **All three** retargeting techniques gave a better sense of touch than the wand.
- **Hybrid warping** got the **highest presence score**, significantly higher than the wand.
- When looking at the hand paths, **body warping** caused many more last-second corrections (31% of reaches) than world (9%) and hybrid (7.5%). Large body warps are more noticeable.
- Participants were surprised and enthusiastic; one said *"my mind is blown"*.
- The authors recommend **hybrid warping**, because it gives the best balance between presence and noticeable side effects.

### Why the authors added touch

Visuals and audio in VR have become very realistic, but touch stayed underdeveloped, and touching nothing is the moment where the illusion "shatters". Real touch makes the experience far more convincing, but real props are expensive to set up. Haptic Retargeting makes realistic touch **cheap and flexible**: a single object can serve a whole virtual scene.

---

## Comparing the two approaches

| | Season Traveller | Haptic Retargeting |
|---|---|---|
| Senses added | Smell, wind, temperature | Touch (and proprioception) |
| Strategy | **Add** real stimuli with extra hardware | **Trick** perception using visual dominance |
| Hardware | Fans, scent pumps, Peltier element on the headset | One ordinary physical cube + tracking |
| Type of sensation | Ambient (the environment) | Interaction (objects in the hand) |
| Key result | Each sense helps; all together is best; smell is strongest | Hybrid warping gives the highest presence |
| Main limitation | Extra devices, scents to refill, smells that linger | Works for similar shapes only; needs predictable reaching |

## My insights

1. **Presence is multisensory.** Both papers show that adding a sense, even a subtle one, measurably increases presence. Vision alone is not enough to make us "believe".
2. **We don't need to simulate everything perfectly.** Haptic Retargeting shows that the brain fills the gaps: a slightly wrong position is accepted because vision dominates. Season Traveller uses one scent per season, not a perfect reconstruction of the smell of a forest. The goal is to give the brain *enough* consistent cues.
3. **The two approaches are complementary.** Season Traveller gives the *atmosphere* (where am I?), Haptic Retargeting gives the *interaction* (what am I touching?). A complete multisensory experience would combine both.
4. **There is a link with my VR Fails post:** the more senses VR captures, the more the user is isolated from reality, which makes safety even more important.

## References

- Ranasinghe, N. et al. (2018). *Season Traveller: Multisensory Narration for Enhancing the Virtual Reality Experience.* CHI 2018. [doi.org/10.1145/3173574.3174151](https://doi.org/10.1145/3173574.3174151)
- Azmandian, M., Hancock, M., Benko, H., Ofek, E., Wilson, A. D. (2016). *Haptic Retargeting: Dynamic Repurposing of Passive Haptics for Enhanced Virtual Reality Experiences.* CHI 2016. [doi.org/10.1145/2858036.2858226](https://doi.org/10.1145/2858036.2858226)
