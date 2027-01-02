---
title: "Theory Strategies Explained"
description: "Our guide for learning what each theory strategy means."
author: "spqcey originally"
contributors: "everyone who has innovated new strategies and the Amazing Community"
draft: false
order: 9
---

## **Table Explanation**

### **Introduction / All Mode**

The current theory simulator was initially made by XLII and is now updated by the [Exponential Idle Sim Team](https://github.com/exponential-developers). The theory sim is run on [this website](https://exponential-developers.github.io/sim-3.0/). Below will go through the individual parts of the output first to learn how to read the sim. Then
we will discuss how to read the strategies output by the sim.

When you first get to the site you will see Mode set to All. We will use only this until a bit later when we talk about the other modes.
The sim values used for this guide will be 40 students and 1e100 for all theories (including Custom Theories). For All mode you first enter your students, then each theory
in order from T1-T8 then each CT in order as they appear in game from top to bottom starting with WSP and ending with BaP. Thus a proper string to enter in the sim would be:

$Students T1 T2 T3 T4 T5 T6 T7 T8 WSP SL EF CSR2 FI FP RZ MF BaP$ But just the values, so for us it would look like: 
$40 100 100 100 100 100 100 100 100 100 100 100 100 100 100 100 100 100$


<h3 class="fake-h3 retain-fake">Updated Theory Sim Video by Snaeky</h3>

<yt data-video-id="el6leMQIJZ0">Updated Theory Sim Video by Snaeky</yt>

**These videos are currently out of date and will be updated when possible but are still good to watch. Please read the link's instructions.**

### **Ratio**

This is the ratio of the manual:auto for $\tau$ gain (2nd column/3rd column). For ratios closer to 1, you should consider only running these theories while offline/idle. For ratios much larger than 1 (even sometimes as little at 1.1), you should consider only running these theories while actively or semi-actively playing the game and not while offline. This is the reason why T5 is considered an active theory and T2 is considered an idle theory.

### **τ/h Active / Idle**

This is the beginning of 2 outputs. Thus, you will see $TX$ have 2 $\frac{\tau}{\text{hour}}$ This refers to the $\frac{\tau}{\text{hour}}$ that you will gain from the active or idle strategy of that theory that the sim calculated to be the most optimal with current information and strategies. The active strategy is desplayed on top, while the idle one is displayed on the bottom. The rate is defined as $\frac{\log(\tau\text{ gained})}{\text{publication time in hours}}$. For example, if you gain 1e10 $\tau$ over a 2 hr run then your rate for that theory is 5 $\frac{\tau}{\text{hr}}$. Use these values to compare to other theories if you plan to do active strategies for that following publication.

### **Multi Active / Idle**

This is the optimal multiplier that you should publish at for the given active strategy for that **single publication**. The multiplier can change drastically between publications based on theory, when variables are purchased, and more. This is probably the most important thing to know out of the whole sim along side our next topic

### **Strat Active / Idle**

Full documentation of strategies that are not listed here as well as the full collection is very long. The strategies can be found in the [Theory Strategies Guide](/guides/theory-strategies).

### **Time Active / Idle and Pub Time**

This is the time it took the simulator to publish for the active or idle strategy. This is a mere approximation for humans due to not being perfect and due to offline play.

### **Δτ Active / Idle**

This will tell you how much $\tau$ is gained between publications for the active or idle strategy.

$\Delta\tau$ is defined as the quantity $\frac{\tau_{final}}{\tau_{initial}}$ or $\log_{10}(\tau_{final})$ - $\log_{10}(\tau_{initial})$. Ex: If $\Delta\tau$ was equal to 1e3 and the starting $\tau$ was e100, the sim published at e103 $\tau$.

**You should not publish at this $\tau$ value** in most circumstances. Many theories can vary from human execution due to the sim be­ing perfect or nearly perfect at the specific strategy. This is most apparent most when publications are still too fast to do the active strategies properly. If you input your $\tau$ as 1eXXXX, then you should definitely not publish at this unless your $\tau$ is exactly 1eXXXX and not x.xxeXXXX. Use this number as a reference for when to look out for the multiplier instead of an exact figure.

## Modulus Explanation

A "%" can be seen in the table of some strategies. The “%” indicates modulus, which to simplify, is the remainder of a division.

So,

13 % 10 = 3

21 % 10 = 1

20 % 10 = 0

Because the modulus used is mod10, and we use a base 10 numbering system, we can look at the last digit of the level to easily find the result of the modulus.

So, 214<u>**5**</u> % 10 = <u>**5**</u>

Do note that the modulus number used in different strategies of a theory can be different (i.e., any number other than 10, one is advised to refer the respective modulus number in the specific strategies of interest in the following sections.

## General Principles of Naming Strategies (June 2026 Edition)

In relation to the naming of a strategy, a systemic framework has been proposed to properly name a strategy of a theory in terms of a combination of elements, in which the framework was described and summarised as below:

[Theory Name] [<dark-green>Variant</dark-green>] [<green>Special Name</green>] [<orange>MS</orange>] [<blue>Variables</blue>] [<red>No</red> <blue>Variables</blue>] [<yellow>d/Mod/Ratio</yellow>] [<light-red>Burst</light-red> <blue>Variables</blue>] [<orange>Reset</orange>] [<orange>SingleMS</orange>] [<red>Stop</red> <blue>Variables</blue>] [<green>Rcv</green>] [<light-blue>Coast/MC</light-blue>]     [<dark-green>A</dark-green><green>d</green><orange>d</orange><blue>i</blue><red>t</red><blue>i</blue><yellow>o</yellow><light-red>n</light-red><green>s</green>] 

### Theory Name

This part includes information about what theory does the strategy is applicable to, i.e., either one of T1, T2, T3, T4, T5, T6, T7, T8, WSP, SL, EF, CSR2, FI, FP, RZ, MF or BaP.

### <dark-green>Variant</dark-green>

This is an optional component (i.e., not all strategies include this as part of the name). This is presented in strategies in which <u>multiple strategies are combined into one single hybrid strategy and used simultaneously in any part of a publication</u>. A famous example of <dark-green>Variant</dark-green> strategy is MF<dark-green>Variant</dark-green><yellow>dxdxdx</yellow> in MF. The activeness of a <dark-green>Variant</dark-green> strategy depends on the activeness of the multiple strategies combined. For MF<dark-green>Variant</dark-green><yellow>dxdxdx</yellow>, it is an active strategy as MF<yellow>d</yellow>, MF<yellow>d2</yellow> and MF<yellow>d3</yellow> are all active strategies.

### <green>Special Name</green>

This is an optional component. A <green>Special Name</green> element indicates <u>a relatively unique characteristic of the strategy that is only limited to the corresponding strategy or theory</u>. The use of a <green>Special Name</green> element is by exclusion, i.e., it was only used when the nature of a strategy is <u>impossible to be stratified and categorised into the subsequent elements</u>. Famous examples of strategies that have such elements are T3<yellow>d</yellow><green>Stage</green> (Previously named T3<green>Play2</green>), T5<green>ManageQ</green><yellow>Mod</yellow> (Previously named T5<green>AI2</green>) and RZ<green>BH</green><orange>Rewind</orange>. The activeness of a strategy with a <green>Special Name</green> element is usually either active or very active. Do note the exception of arrangement of components in T3<yellow>d</yellow><green>Stage</green> to avoid misunderstanding of the word “Staged” as a past tense.

### <orange>MS</orange>

This is an optional component. <orange>MS</orange> stands for <u><orange>**M**</orange></u>ilestone <u><orange>**S**</orange></u>wap. A milestone swap strategy is described as a strategy in which <u>milestone points are swapped continuously at an interval during any part of a publication</u>, it can be alternately between two or more milestones, or in and out the same milestone. Famous examples of <orange>MS</orange> strategy include T2<orange>MS</orange>, SL<orange>MS</orange> and FP<orange>MS</orange>. The activeness of a <orange>MS</orange> strategy is either active or very active. 

### <blue>Variables</blue>

This is an optional component. The appearance of <blue>Variables</blue> elements usually is to allow one to know <u>which variable(s) to be bought among a set of variables while not buying the ones not listed</u>. This element will be used instead of the <red>No</red> <blue>Variables</blue> element <u>when the number of variables bought is not less than that of not bought</u>. Famous examples of strategies that have such elements are T4<blue>C3</blue>, T6<blue>C5</blue> and T7<blue>C12</blue>. The activeness of a <blue>Variables</blue> strategy depends on the activeness of other components of the strategy.

### <red>No</red> <blue>Variables</blue>

This is an optional component. The appearance of <red>No</red> <blue>Variables</blue> elements usually is to allow one to know <u>which variable(s) not to be bought</u>. This element will be used instead of the <blue>Variables</blue> element <u>when the number of variables bought is less than that of not bought</u>. Famous examples of strategies that have such elements are T3<red>No</red><blue>C13C32C33</blue>, T7<red>No</red><blue>C12</blue> and T8<red>No</red><blue>C35</blue>. The activeness of a <red>No</red> <blue>Variables</blue> strategy depends on the activeness of other components of the strategy.

### <yellow>d</yellow>, <yellow>Mod</yellow>, <yellow>Ratio</yellow>

This is an optional component. To better acknowledge the power of variables and experience a faster progression of theory, one would buy variables with a certain set of criteria, namely <yellow>d</yellow> (<yellow><u>**D**</u></yellow>ouble chase), <yellow>Mod</yellow> (<yellow><u>**Mod**</u></yellow>ded chase), or <yellow>Ratio</yellow> (chase of other parameters).

- <yellow>d</yellow> strategy is constructed by a set of criteria <u>using only simple percentages of relative cost ratio between two or more variables</u>. Examples of <yellow>d</yellow> strategy include EF<yellow>d</yellow>, RZ<yellow>d</yellow> and MF<yellow>d</yellow>.

- <yellow>Mod</yellow> strategy is constructed by a set of criteria <u>using at least one modulus arguments of relative cost ratio between two or more variables</u>. Examples of <yellow>Mod</yellow> strategy include T5<green>ManageQ</green><yellow>Mod</yellow> (Previously named T5<green>AI2</green>), T6<red>No</red><blue>C34</blue><yellow>Mod</yellow> (Previously named T6<green>AI</green>), CSR2<yellow>Mod</yellow> (Previously named CSR2<green>XL</green>). The priority of <yellow>Mod</yellow> is higher than <yellow>d</yellow> if they coexist. Interestingly most previously named <green>AI</green> strategies were <yellow>Mod</yellow>.

- <yellow>Ratio</yellow> strategy is constructed by a set of criteria using <u>any rules between a variable and another parameter which is not the cost of a variable</u>. Examples of <yellow>Ratio</yellow> strategy include T1<yellow>Ratio</yellow> (Chase with current $\rho$). <yellow>Ratio</yellow> can coexist with <yellow>d</yellow> or <yellow>Mod</yellow>.

There are a few exceptions to this naming system despite review, including RZ<yellow>d</yellow> (Comparison with lvl for c1), in which the underlying mechanism highly mimics either one of the above-mentioned elements. The activeness of a <yellow>d</yellow>, <yellow>Mod</yellow> and/or <yellow>Ratio</yellow> strategy is either active or very active.

### <light-red>Burst</light-red> <blue>Variables</blue>

This is an optional component that usually appears in <yellow>Mod</yellow> strategy only. <light-red>Burst</light-red> <blue>Variables</blue> indicates <u>temporarily overwriting a preset of buying criteria and autobuying the variable(s) in a large quantity at the end of a modulus cycle for a significant increase of any kind of parameter(s)</u>.  Famous examples of a <light-red>Burst</light-red> <blue>Variables</blue> strategy include FP<yellow>Mod</yellow><light-red>Burst</light-red><blue>C1</blue> and BaP<yellow>Mod</yellow><light-red>Burst</light-red><blue>C1</blue> (Previously named BaP<green>AI</green>). The activeness of a <light-red>Burst</light-red> <blue>Variables</blue> strategy is either active or very active.

### <orange>Reset</orange>

This is an optional component. <orange>Reset</orange> is a part of a strategy in which <u>the state of a theory is reversed temporarily to any previous state</u>. Unlike <orange>MS</orange>, <orange>Reset</orange> practically does not have a second state of milestone allocation, or the time of it is infinitely small. Famous examples of <orange>Reset</orange> strategy include T8<yellow>Mod</yellow><orange>Reset</orange> (Previously named T8<green>PlaySolarSwap</green>) and RZ<green>BH</green><orange>Rewind</orange> (Despite it not being named as a <orange>Reset</orange>, its function is equivalent as a <orange>Reset</orange> strategy). The activeness of a <orange>Reset</orange> strategy is either active or very active.

### <orange>SingleMS</orange>

This is an optional component. <orange>SingleMS</orange> strategy was previously named differently in multiple theories, which was unified afterwards. Slightly different to <orange>MS</orange>, <orange>SingleMS</orange> is a part of a strategy in which <u>milestone points are swapped only once in a publication</u>, it can be alternately between two or more milestones, or in and out the same milestone. Examples of <orange>SingleMS</orange> strategy include T2<orange>SingleMS</orange> (Previously named T2<green>QS</green>), FI<orange>SingleMS</orange> (Previously named FI<green>PermaSwap</green>) and RZ<orange>SingleMS</orange> (Previously named RZ<green>MS</green>). The activeness of a <orange>SingleMS</orange> strategy is usually semi-idle in isolation; the strategy can be more active when combined with other components. 

### <red>Stop</red> <blue>Variables</blue>

This is an optional component. The appearance of <red>Stop</red> <blue>Variables</blue> elements usually is to allow one to know <u>which variable(s) are discontinued to be bought after a particular time of a publication</u>. Famous examples of strategies that have such elements are T4<blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue> (Previously known as T4<blue>C3</blue><green>d</green><blue>C12</blue><green>rcv</green>), T6<blue>C125</blue><red>Stop</red><blue>C12</blue> (Previously known as T6<green>SNAX</green>) and WSP<red>Stop</red><blue>C1</blue>. The activeness of a <red>Stop</red> <blue>Variables</blue> strategy is usually semi-idle in isolation; the strategy can be more active if other components are considered. 

### <green>Rcv</green>

This is an optional component. <green>Rcv</green> stands for <green><u>**R**</u></green>e<green><u>**c**</u></green>o<green><u>**v**</u></green>ery. The appearance of <green>Rcv</green> in a strategy usually indicates <u>a transition of stage and buying criteria before and after the previous publication mark</u> of a theory. A <green>Rcv</green> strategy can be subclassified into the following two categories.

- <green>RcvA</green> stands for <green><u>**A**</u></green>ctive <green><u>**R**</u></green>e<green><u>**c**</u></green>o<green><u>**v**</u></green>ery, in which <u>an active strategy is involved before recovery and an idle strategy is involved after recovery</u>. Examples of <green>RcvA</green> strategy include T3<red>No</red><blue>C11C13C21</blue><red>Stop</red><blue>B1C3X</blue><green>RcvA</green> (Previously named T3<green>SNAXd</green><blue>C12</blue>), T5<green>RcvA</green> and T5<green>RcvA2</green> (Previously named T5<green>Idle</green> and T5<green>Idle2</green> respectively).

- <green>RcvI</green> stands for <green><u>**I**</u></green>dle <green><u>**R**</u></green>e<green><u>**c**</u></green>o<green><u>**v**</u></green>ery, in which <u>an idle strategy is involved before recovery and an active strategy is involved after recovery</u>. Examples of <green>RcvI</green> strategy include T6<blue>C5</blue><yellow>Mod</yellow><green>RcvI</green> (Previously named T6<blue>C5</blue><green>dIdleRecovery</green>) and WSP<yellow>Mod</yellow><green>RcvI</green> (Previously named WSP<green>PostRecovery</green><red>Stop</red><blue>C1</blue>).

The activeness of a <green>Rcv</green> strategy depends on the activeness of other components of the strategy.

### <green>PT</green>
This is an optional component. <green>PT</green> stands for <green><u>**P**</u></green>ublication <green><u>**T**</u></green>able. A <green>PT</green> strategy is described as altering publication points of each publication such that a shorter time is used to achieve a certain $\tau$. Examples of PT strategy include WSP<green>PT</green>, CSR2<green>PT</green> and BaP<green>PT</green> (Previously included in BaP<green>AI</green>). The activeness of a <green>PT</green> strategy is usually semi-idle in isolation; the strategy can be more active if other components are considered. Do note that <green>PT</green> strategy often results in lower rates in individual publication.

### <light-blue>Coast</light-blue>

This is an optional component. Whenever the strategies include the word <light-blue>Coast</light-blue>, it indicates the end point of variable purchases in a publication. It generally appears in all strategies possibly, with the substring after the name of the strategies being the last variable purchase level in the publication. After such conditions are fulfilled, one should not buy any variables and wait until the $\rho$ or $\tau$ reaches the indicated location provided by [the sim](https://exponential-developers.github.io/sim-3.0/).

For example, if a result of "T6<red>No</red><blue>C34</blue><yellow>Mod</yellow><light-blue>Coast q1: 425 r1: 36</light-blue>" strat and max rho "5e204" are provided by the sim. One should be expected to complete the publication with

- the strategy indication listed in T6<red>No</red><blue>C34</blue><yellow>Mod</yellow>;
- last level of $q_1$ and $r_1$ being bought is <light-blue>level 425</light-blue> and <light-blue>level 36</light-blue> respectively;
- not buying any variables after the above criteria are satisfied; and
- wait and publish at 5e204 $\rho$.

All strategies with <light-blue>Coast</light-blue> as a part of its name will be represented similar to the example illustrated above, except one theory — BaP. For BaP, coasting starts if current $\rho > \frac{1}{25}$ publication $\rho$.

Once the word <light-blue>Coast</light-blue> appears in the name of a strategy, its activeness is at least semi-idle.

### <light-blue>MC</light-blue>

This is an optional component. <light-blue>MC</light-blue> stands for <light-blue><u>**M**</u></light-blue>ultivariable <light-blue><u>**C**</u></light-blue>oast. A multivariable coasting strategy includes <u>stop buying variables gradually at different times of a publication</u>, usually associated with publication multipliers as boundary conditions.  Famous examples of <light-blue>MC</light-blue> theory include T2<light-blue>MC</light-blue> and T8<light-blue>MC</light-blue> (Previously named T8<green>SNAX</green>). The activeness of a <light-blue>MC</light-blue> strategy is usually semi-idle in isolation; the strategy can be more active if other components are considered. 


## Main Theories

### Theory 1: Recurrence Relations

#### Strategy Basis

A unique part of T1 is the nature of recursion, in which it includes $\rho$ as part of the manipulation of $\dot{\rho}$. Therefore, previous values of $\rho$ directly affect the growth of $\rho$ after a variable purchase. It is most ideal to strike a balance between damping the recovery by purchasing too early and delaying the effect of variables by purchasing too late. Hence the buying criteria were carefully set as below.

#### Active Strategies

Caption: T1<yellow>ModRatio</yellow>, T1<yellow>Ratio</yellow>;
Class: strat_split;

| INVIS | T1<yellow>ModRatio</yellow> | T1<yellow>Ratio</yellow> |
| ----- | -------------------------- | ------------------------ |
| $q_1$ | Buy if<div style="text-align:left;">(1) $q_1$ cost $\times (6+$ lvl % $10) < q_2$ cost; **AND**</br>(2) $q_1$ cost $\times (15+ $ lvl % $10)<c_4$ cost; **AND**</br>(3) $\rho>5 q_1$ cost | Buy if $\rho > 10 \times q_1$ cost</div> |
| $q_2$ | | Buy if $\rho > 1.11 \times q_2$ cost |
| $c_1$ | | Buy if $\rho > 10 \times c_2$ ratio\* $\times c_1$ cost |
| $c_2$ | | Buy if $\rho > c_2$ ratio\* $\times c_2$ cost |
| $c_3$ | | Buy if $\rho > c_3$ ratio\*\* $\times c_3$ cost |
| $c_4$ | | CHECK |

Class: strat_split;
Caption: $c_2$ ratio\* and $c_3$ ratio\*\*;

| $\rho$ | $c_2$ ratio\* | $c_3$ ratio\*\* |
| ------ | ------------- | --------------- |
| Less than e300 | ![c_2 Ratio](/images/t1ratioc2ratio.png) | 1 |
| e300 - e450 | REDX | 1.1 |
| e450 - e550 | ROWSPAN | 2 |
| e550 - e655 | ROWSPAN | 5 |
| More than e655 | ROWSPAN | 10 |

#### Idle Strategies

T1<blue>C34</blue> — Autobuy $c_3$ and $c_4$ only
T1<blue>C4</blue> — Autobuy $c_4$ only
T1 — Autobuy all

### Theory 2: Differential Calculus

#### Strategy Basis

In T2, the theory progresses by using the rate of change of variables for growing the value of the next layer of variables. It works similar to $x_1$ to $x_8$ in $f(t)$ progression. Hence, one should allow time for layers of $q$ and $r$ variables to build up over time, which is the major reason for the long-term idle strategy in T2.

#### Non-Swapping Strategies

T2<light-blue>MC</light-blue>, T2<light-blue>MC2</light-blue>, T2<light-blue>MC3</light-blue>

Caption: Publication Multiplier To Stop Buying Variables At;
class: breakdown;

| INVIS        | T2<light-blue>MC</light-blue> | T2<light-blue>MC2</light-blue> | T2<light-blue>MC3</light-blue> |
| ------------ | ----------------------------- | ------------------------------ | ------------------------------ |
| $q_4$, $r_4$ | 1,150 | 550   | 750   |
| $q_3$, $r_3$ | 2,250 | 2,050 | 1,700 |
| $q_2$, $r_2$ | 2,900 | 2,700 | 2,650 |
| $q_1$, $r_1$ | 4,650 | 3,500 | 3,700 |

#### T2<orange>MS</orange>/T2<orange>SingleMS</orange>

T2 milestones aid progression of the publication by either increasing a new layer of stacking, or increasing exponents of $q_1$ and $r_1$. By careful observation, one can conclude the effect of each of the milestones.

Class: strat_left;

|                                           |                                    |                                              |
| ----------------------------------------- | ---------------------------------- | -------------------------------------------- |
| 1<sup>st</sup> & 2<sup>nd</sup> Milestone | Unlock new $q$ & $r$ layers.       | Increases $\rho$ <u>gradually over time</u>. |
| 3<sup>rd</sup> & 4<sup>th</sup> Milestone | Increases $q_1$ & $r_1$ exponents. | Increases $\rho$ <u>instantaneously</u>.     |

With the first two milestones affecting $\rho$ gradually over time and the last two milestones affecting $\rho$ instantaneously, one would like to maximize the benefits from both sides by swapping between milestones, which forms the basis of "milestone swapping". By striking a balance between the time used in the two phases, one can benefit maximally from the advantages on both sides. Milestone swapping terminates at e250 $\rho$ when all milestone points are allocated in all available milestone slots.

Caption: T2<orange>MS</orange> Stages;
Class: breakdown;

| Stage   | Milestone Priority | Duration | Effect             |
| ------- | ------------------ | -------- | ------------------ |
| <orange>Stage 1</orange> | 3 → 4 → 1 → 2 | 10 sec | $\rho$ gain via. $q$, $r$ exponents |
| <orange>Stage 2</orange> | 1 → 2 → 3 → 4 | 40 sec | Boost $q$, $r$ ($q$ priority)       |
| <orange>Stage 3</orange> | 3 → 4 → 1 → 2 | 10 sec | $\rho$ gain via. $q$, $r$ exponents |
| <orange>Stage 4</orange> | 2 → 1 → 3 → 4 | 40 sec | Boost $r$, $q$ ($r$ priority)       |

T2<orange>SingleMS</orange> — Swap from <orange>Stage 2</orange> to <orange>Stage 3</orange> when the corresponding Publication Multiplier is reached.

Class: breakdown;

| Publication $\rho$ | Publication Multiplier |
| ------------------ | ---------------------- |
| Less than e75      | 10                     |
| e75 - e150         | 200                    |
| e150 - e200        | 600                    |
| e200 - e225        | 100                    |
| e225 - e250        | 25                     |

### Theory 3: Linear Algebra

#### Strategy Basis

With the self-explanatory name of T3, the theory progresses using the concept of matrix multiplications. The theory first progresses with a 2 × 2 matrix with 2 variables ($\rho_1$ and $\rho_2$) followed by a 3 × 3 matrix with 3 variables ($\rho_3$ added), in which the different $\rho$'s assist in buying different variables. Since the result $\dot{\rho}$ growths take an additive nature, it is essential to recognize the dominant term in each of the row entries as well as the influence of a variable which was purchased using the $\rho$ of other row entries. To fully evaluate each of the entries and the relative strength of other entries, a series of strategies were proposed to accompany different stages of T3 when the dominating terms change. The execution of these strategies can have a large variety of activeness, from relatively active T3<yellow>d</yellow><green>Stage</green> and T3<red>No</red><blue>C11C13C21</blue><red>Stop</red><blue>B1C3X</blue> strategies, to relatively idle targeted variable purchase strategies such as T3<blue>ρ2</blue> and T3<red>No</red> derivatives.

Near to the end of the publication, one would like not to purchase any $\rho_1$ variables, as $\rho_1$ is the only $\rho$ variable contributing to $\tau$, the end product of T3. This forms the later part of the story for T3<green>Play</green>, T3<red>No</red><blue>C11C13C21</blue><red>Stop</red><blue>B1C3X</blue>, and T3<blue>ρ2</blue> strategies, when one discontinued buying variables that require $\rho_1$ currency.

#### T3<yellow>d</yellow><green>Stage</green> (Active)

Caption: T3<yellow>d</yellow><green>Stage</green>;
Class: strat_split;

| INVIS | <orange>Stage 1</orange><br>(e1 before Recovery) | <orange>Stage 2</orange><br>(Pub. Multi. < 1.2) | <orange>Stage 3</orange><br>(Pub. Multi. 1.2-2.4) | <orange>Stage 4</orange><br>(Pub. Multi > 2.4) |
| ----- | - | - | - | - |
| $b_1$ | Buy if $b_1$ cost $<\frac{1}{8}\times c_{31}$ cost | | | REDX |
| $b_2$ | | Buy if $b_2$ cost $<\frac{1}{5}\times c_{32}$ cost | Buy if $b_2$ cost $<\frac{1}{8}\times c_{12}$ cost | CHECK |
| $b_3$ | | | Buy if $b_3$ cost $<\frac{1}{8}\times c_{23}$ cost | CHECK |
| $c_{11}$ | | | | REDX |
| $c_{12}$ | | Buy if $c_{12}$ cost $<\frac{1}{100}\times c_{32}$ cost | | CHECK |
| $c_{13}$ | | | | REDX |
| $c_{21}$ | | | | REDX |
| $c_{22}$ | | Buy if $c_{22}$ cost $<\frac{2}{5} \times c_{32}$ cost | Buy if $c_{22}$ cost $<\frac{1}{8} \times c_{12}$ cost | REDX |
| $c_{23}$ | | | | CHECK |
| $c_{31}$ | CHECK | | | REDX |
| $c_{32}$ | | CHECK | Buy if $c_{32}$ cost $<\frac{1}{8} \times c_{12}$ cost | REDX |
| $c_{33}$ | | Buy if $c_{33}$ cost $\frac{1}{10} \times c_{23}$ cost | | REDX |

#### T3<red>No</red><blue>C11C13C21</blue><red>Stop</red><blue>B1C3X</blue> Derivatives (Active)

Caption: T3<red>No</red><blue>C11C13C21</blue><red>Stop</red><blue>B1C3X</blue><green>RcvA</green>, T3<red>No</red><blue>C11C13C21</blue><red>Stop</red><blue>B1C3X</blue>;
Class: strat_split;

| INVIS | Before Recovery | After Recovery |
| ----- | --------------- | -------------- |
| $b_1$ | CHECK | REDX |
| $b_2$ | | CHECK |
| $b_3$ | | CHECK |
| $c_{11}$ | | REDX |
| $c_{12}$ | [class="dashed_b";] Buy if $c_{12}$ cost $<\frac{1}{100} c_{32}$<br>(T3<red>No</red><blue>C11C13C21</blue><red>Stop</red><blue>B1C3X</blue><green>RcvA</green>) | CHECK |
| ROWSPAN | CHECK<br>(T3<red>No</red><blue>C11C13C21</blue><red>Stop</red><blue>B1C3X</blue>) | CHECK |
| $c_{13}$ | | REDX |
| $c_{21}$ | | REDX |
| $c_{22}$ | | CHECK |
| $c_{23}$ | | CHECK |
| $c_{31}$ | CHECK | REDX |
| $c_{32}$ | CHECK | REDX |
| $c_{33}$ | CHECK | REDX |

#### T3<blue>ρ2</blue> Derivatives (Active-Idle)

Caption: T3<blue>ρ2C23</blue><yellow>d</yellow>, T3<blue>ρ2C23</blue>, T3<blue>ρ2C23C33</blue><yellow>d</yellow>, T3<blue>ρ2C23C33</blue>, T3<blue>ρ2C23C31</blue><yellow>d</yellow>, T3<blue>ρ2C23C31</blue>;
Class: strat_split;


| INVIS | T3<blue>ρ2C23</blue><yellow>d</yellow>, T3<blue>ρ2C23</blue> | T3<blue>ρ2C23C33</blue><yellow>d</yellow>, T3<blue>ρ2C23C33</blue> | T3<blue>ρ2C23C31</blue><yellow>d</yellow>, T3<blue>ρ2C23C31</blue> |
| ----- | - | - | - |
| $b_1$ | | REDX | [class="dashed_b";]Buy if $b_1$ cost $<\frac{1}{8} c_{31}$ cost<br>(T3<blue>ρ2C23C31</blue><yellow>d</yellow>) | 
| ROWSPAN | | ROWSPAN | CHECK<br>(T3<blue>ρ2C23C31</blue>) | 
| $b_2$ | | [class="dashed_b";]Buy if $b_2$ cost $<\frac{1}{3}$ min$\left(c_{12},c_{22},c_{32}\right)$ cost<br>(T3<blue>ρ2C23</blue><yellow>d</yellow>, T3<blue>ρ2C23C33</blue><yellow>d</yellow>) | [class="dashed_b";]Buy if $b_2$ cost $<\frac{1}{5}$ min$\left(c_{12},c_{22},c_{32}\right)$ cost<br>(T3<blue>ρ2C23C31</blue><yellow>d</yellow>) |
| ROWSPAN | | | CHECK<br>(T3<blue>ρ2C23</blue>, T3<blue>ρ2C23C33</blue>, T3<blue>ρ2C23C31</blue>) |
| $b_3$ | | [class="dashed_b";]Buy if $b_3$ cost $<\frac{1}{9} c_{23}$ cost<br>(T3<blue>ρ2C23</blue><yellow>d</yellow>, T3<blue>ρ2C23C33</blue><yellow>d</yellow>) | [class="dashed_b";]Buy if $b_3$ cost $<\frac{1}{8} c_{23}$ cost<br>(T3<blue>ρ2C23C31</blue><yellow>d</yellow>) |
| ROWSPAN | | | CHECK<br>(T3<blue>ρ2C23</blue>, T3<blue>ρ2C23C33</blue>, T3<blue>ρ2C23C31</blue>) |
| $c_{11}$ | | | REDX |
| $c_{12}$ | | | CHECK |
| $c_{13}$ | | | REDX |
| $c_{21}$ | | | REDX |
| $c_{22}$ | | | CHECK |
| $c_{23}$ | | | CHECK |
| $c_{31}$ | | REDX | CHECK |
| $c_{32}$ | | | CHECK |
| $c_{33}$ | REDX | CHECK | REDX |

#### T3<red>No</red> Derivatives (Active-Idle)

Caption: T3<red>No</red><blue>C13C32C33</blue><yellow>d</yellow>, T3<red>No</red><blue>C13C32C33</blue>, T3<red>No</red><blue>C13C33</blue><yellow>d</yellow>, T3<red>No</red><blue>C13C33</blue>, T3<red>No</red><blue>C11C13C33</blue><yellow>d</yellow>, T3<red>No</red><blue>C11C13C33</blue>;
Class: strat_split;

| INVIS | T3<red>No</red><blue>C13C32C33</blue><yellow>d</yellow>, T3<red>No</red><blue>C13C32C33</blue> | T3<red>No</red><blue>C13C33</blue><yellow>d</yellow>, T3<red>No</red><blue>C13C33</blue> | T3<red>No</red><blue>C11C13C33</blue><yellow>d</yellow>, T3<red>No</red><blue>C11C13C33</blue> |
| ----- | - | - | - |
| $b_1$ | [class="dashed_b";]Buy if $b_1$ cost $<\frac{1}{8}$ min$\left(c_{11},c_{21},c_{31}\right)$ cost<br>(T3<red>No</red><blue>C13C32C33</blue><yellow>d</yellow>) | | [class="dashed_b";]Buy if $b_1$ cost $<\frac{1}{10}$ min$\left(c_{11},c_{21},c_{31}\right)$ cost<br>(T3<red>No</red><blue>C13C33</blue><yellow>d</yellow>, T3<red>No</red><blue>C11C13C33</blue><yellow>d</yellow>) |
| ROWSPAN | | | CHECK<br>(T3<red>No</red><blue>C13C32C33</blue>, T3<red>No</red><blue>C13C33</blue>, T3<red>No</red><blue>C11C13C33</blue>) |
| $b_2$ | [class="dashed_b";]Buy if $b_2$ cost $<\frac{1}{5}$ min$\left(c_{12},c_{22}\right)$ cost<br>(T3<red>No</red><blue>C13C32C33</blue><yellow>d</yellow>) | | [class="dashed_b";]Buy if $b_2$ cost $<\frac{1}{4}$ min$\left(c_{12},c_{22},c_{32}\right)$ cost<br>(T3<red>No</red><blue>C13C33</blue><yellow>d</yellow>, T3<red>No</red><blue>C11C13C33</blue><yellow>d</yellow>) |
| ROWSPAN | | | CHECK<br>(T3<red>No</red><blue>C13C32C33</blue>, T3<red>No</red><blue>C13C33</blue>, T3<red>No</red><blue>C11C13C33</blue>) |
| $b_3$ | [class="dashed_b";]Buy if $b_3$ cost $<\frac{1}{8} c_{23}$ cost<br>(T3<red>No</red><blue>C13C32C33</blue><yellow>d</yellow>) | | [class="dashed_b";]Buy if $b_3$ cost $<\frac{1}{10} c_{23}$ cost<br>(T3<red>No</red><blue>C13C33</blue><yellow>d</yellow>, T3<red>No</red><blue>C11C13C33</blue><yellow>d</yellow>) |
| ROWSPAN | | | CHECK<br>(T3<red>No</red><blue>C13C32C33</blue>, T3<red>No</red><blue>C13C33</blue>, T3<red>No</red><blue>C11C13C33</blue>) |
| $c_{11}$ | | CHECK | REDX |
| $c_{12}$ | | | CHECK |
| $c_{13}$ | | | REDX |
| $c_{21}$ | | | CHECK |
| $c_{22}$ | | | CHECK |
| $c_{23}$ | | | CHECK |
| $c_{31}$ | | | CHECK |
| $c_{32}$ | REDX | | CHECK |
| $c_{33}$ | | | REDX |

#### Other Strategies (Active-Idle)

Caption: T3<blue>C11C12C21</blue><yellow>d</yellow>, T3<blue>C11C12C21</blue>;
Class: strat_split;

| INVIS | T3<blue>C11C12C21</blue><yellow>d</yellow> | T3<blue>C11C12C21</blue> |
| ----- | ------------------------------------------ | ------------------------ |
| $b_1$ | Buy if $b_1$ cost $<\frac{1}{7}$ min$\left(c_{11},c_{21}\right)$ cost | CHECK |
| $b_2$ | Buy if $b_2$ cost $<\frac{1}{5} c_{12}$ cost | CHECK |
| $b_3$ | | REDX |
| $c_{11}$, $c_{12}$, $c_{21}$ | | CHECK |
| Other Variables | | REDX |

T3 — Autobuy all

### Theory 4: Polynomials

#### Active Strategies

Caption: T4<orange>MS</orange><red>No</red><blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>, T4<red>No</red><blue>C4</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>, T4<blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>;
Class: strat_split;

| INVIS | Before Recovery | After Recovery |
| ----- | --------------- | -------------- |
| $c_1$ | [class="dashed_b";] Buy if $c_1$ cost $< \frac{1}{10}$ min$\left(c_2,c_4,c_5\right)$ cost<br>(T4<orange>MS</orange><red>No</red><blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>) | REDX |
| ROWSPAN | Buy if $c_1$ cost $\times (11 + $ lvl % $10) / 2$ $< $ min$\left(c_2,c_3\right)$ cost<br>(T4<red>No</red><blue>C4</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>, T4<blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>) | ROWSPAN |
| $c_2$ | CHECK | REDX |
| $c_3$ | | [class="dashed_b";]CHECK<br>(T4<red>No</red><blue>C4</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>, T4<blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>) |
| ROWSPAN | | REDX<br>(T4<orange>MS</orange><red>No</red><blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>) |
| $c_4$ | | [class="dashed_b";]CHECK<br>(T4<orange>MS</orange><red>No</red><blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>) |
| ROWSPAN | | REDX<br>(T4<red>No</red><blue>C4</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>, T4<blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>) |
| $c_5$ | | [class="dashed_b";]Buy if $c_6$ cost $< \frac{9}{5} c_3$ cost<br>(T4<red>No</red><blue>C4</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>) |
| ROWSPAN | | CHECK<br>(T4<orange>MS</orange><red>No</red><blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>) |
| ROWSPAN | | REDX<br>(T4<blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>) |
| $c_6$ | | [class="dashed_b";]CHECK<br>(T4<orange>MS</orange><red>No</red><blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>, T4<red>No</red><blue>C4</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>) |
| ROWSPAN | | REDX<br>(T4<blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>) |
| $q_1$ | | [class="dashed_b";]Buy if $q_1$ cost $< \frac{1}{10} q_2$ cost<br>(T4<orange>MS</orange><red>No</red><blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>, T4<blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>) |
| ROWSPAN | | Buy if $q_1$ cost $\times (11 + $ lvl % $10) / 2$ $< q_2$ cost<br>(T4<red>No</red><blue>C4</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>) |
| $q_2$ | | CHECK |
| Milestone Swap<br>(T4<orange>MS</orange><red>No</red><blue>C3</blue><yellow>d</yellow><red>Stop</red><blue>C12</blue>) | 2 → 3 → 1 | [class="dashed_b";]<orange>Stage 1</orange> (1 min): 1 → 3 → 2 |
| ROWSPAN | ROWSPAN | <orange>Stage 2</orange> (1 min): 3 → 1 → 2 |

#### Active-Idle Strategy Pairs

Caption: T4<blue>C3</blue><yellow>Mod</yellow>, T4<blue>C3</blue>;
Class: strat_split;
Header rows: 2;

| INVIS | T4<blue>C3</blue> | | T4<blue>C3</blue><yellow>Mod</yellow> |
| ----- | ----------------- | --------------- | -------------- |
| ROWSPAN | ROWSPAN | Before Recovery | After Recovery |
| $c_3$ | | | CHECK |
| $q_1$ | CHECK | | Buy if $q_1$ cost $\times (10 + $ lvl % $10) <$ min$\left(q_2,c_3\right)$ cost |
| $q_2$ | | CHECK | Buy if $q_2$ cost $<\frac{1}{3} c_3$ cost |
| Other Variables | | | REDX |

Caption: T4<blue>C123</blue><yellow>Mod</yellow>, T4<blue>C123</blue>;
Class: strat_split;

| INVIS | T4<blue>C123</blue> | T4<blue>C123</blue><yellow>Mod</yellow> |
| ----- | ----------------- | ----------------------------------- |
| $c_1$ | CHECK | Buy if $c_1$ cost $\times (11 + $ lvl % $10) / 2 <$ min$\left(c_2,c_3\right)$ cost |
| $c_2$ | | CHECK |
| $c_3$ | | CHECK |
| $q_1$ | CHECK | Buy if $q_1$ cost $<\frac{1}{10} q_2$ cost |
| $q_2$ | | CHECK |
| Other Variables | | REDX |

Caption: T4<blue>C4</blue><yellow>Mod</yellow>, T4<blue>C4</blue>;
Class: strat_split;
Header rows: 2;

| INVIS | T4<blue>C4</blue> | | T4<blue>C4</blue><yellow>Mod</yellow> |
| ----- | ----------------- | --------------- | -------------- |
| ROWSPAN | ROWSPAN | Before Recovery | After Recovery |
| $c_4$ | | | CHECK |
| $q_1$ | CHECK | | Buy if $q_1$ cost $\times (11 + $ lvl % $10) / 2 <$ min$\left(q_2,c_4\right)$ cost |
| $q_2$ | | CHECK | Buy if $q_2$ cost $<\frac{2}{3} c_4$ cost |
| Other Variables | | | REDX |

Caption: T4<blue>C12</blue><yellow>Mod</yellow>, T4<blue>C12</blue>;
Class: strat_split;

| INVIS | T4<blue>C12</blue> | T4<blue>C12</blue><yellow>Mod</yellow> |
| ----- | ----------------- | ----------------------------------- |
| $c_1$ | CHECK | Buy if $c_1$ cost $\times (11 + $ lvl % $10) / 2$ $< c_2$ cost |
| $c_2$ | | CHECK |
| Other Variables | | REDX |

#### Idle Strategies

T4<blue>C56</blue> — Autobuy $c_5$, $c_6$, $q_1$, and $q_2$ only
T4<blue>C5</blue> — Autobuy $c_5$, $q_1$, and $q_2$ only
T4 — Autobuy all

### Theory 5: Logistic Function

#### Strategy Basis

Exploring the role of $c_2$ in $q$ growth is very essential for progression of the publication in T5. Due to the construction of the $\dot{q}$ formula in T5, one can observe that buying $c_2$ increases the maximum value of $q$ on one hand, yet it decreases/halves the speed of $q$ reaching its maximum value on the other hand. Therefore, it is very essential for one not to buy too many $c_2$ levels at once, especially at the beginning of the publication.

To remind users about the effect of $c_2$ brings to T5, <green>ManageQ</green> will be used in subsequent T5 strategies to represent buying $c_2$ levels at an appropriate speed of not dampening the growth of $q$ too much at the beginning of the publication.

###### For more information, see T5 [equation description](/guides/theories-5-8/#theory-5-equation-description) and [Bicycle Analogy](/guides/theories-5-8/#bicycle-analogy-alternative-explanation-of-and-interactions).

#### Strategies Summary

Caption: T5<green>ManageQ</blue><yellow>Mod</yellow>, T5<green>RcvA</green>, T5<green>RcvA2</green>, T5;
Class: strat_split;

| INVIS | T5 | T5<green>RcvA</green>, T5<green>RcvA2</green> | T5<green>ManageQ</blue><yellow>Mod</yellow> |
| ----- | -- | --------------------- | ------------------------------------------- |
| $q_1$ | | CHECK | Buy if $q_1$ cost $\times (3+$ lvl % $10) <$ min$\left(q_2,c_2,c_3\right)$ cost |
| $q_2$ | | | CHECK |
| $c_1$ | | CHECK | Buy if $q \times 1.5 < q_{\text{max}}$ |
| $c_2$ | CHECK | | Buy if $q \times 1.5 > q_{\text{max}}$ |
| $c_3$ | | | CHECK |
| | | | [FOOT;]$q_{\text{max}} = c_2 \times c_3^{1.1}$ |

For T5<green>RcvA</green> and T5<green>RcvA2</green>, sim 3.0 will present the result as T5<green>RcvA</green> <light-blue>xexxx</light-blue> or T5<green>RcvA2</green> <light-blue>c1: xxx</light-blue>. The <light-blue>xexxx</light-blue> or <light-blue>c1: xxx</light-blue> part was the starting point of coast. It mimics the function of [<light-blue>Coast</light-blue> strategy](#coast-strategy) and hence will not be repeated here.

Caption: T5<orange>MS</orange><yellow>d</yellow>;
Class: strat_split;

| INVIS | <orange>Stage 1</orange> (2 → 3 → 1) | <orange>Stage 2</orange> (1 → 2 → 3) |
| ----- | ------------------- | ------------------- |
| $q_1$ | | Buy if $q_1$ cost $< \frac{1}{6} \times$ min$\left(q_2,c_2,c_3\right)$ cost |
| $q_2$ | | CHECK |
| $c_1$ | | Buy if $q < \frac{4}{5} \times q_{\text{max}}$ |
| $c_2$ | REDX | CHECK |
| $c_3$ | | CHECK |
| Milestone Swap | If $q < \frac{3}{4} \times q_{\text{max}}$ | If $q > \frac{3}{4} \times q_{\text{max}}$ |
| | |  [FOOT;]$q_{\text{max}} = c_2 \times c_3$ before $e125 \rho$, and $q_{\text{max}} = c_2 \times c_3^{1.05}$ after $e125 \rho$ |

###### For more information on the human implementation of the strategies, see [pre-T9](/guides/theories-5-8/#active) or [post-T9](/guides/endgame/#t5-routing) explanations.

T5<green>PT</green> — Altering publication points by following a publication table to account changes for $c_3$ cycle.

### Theory 6: Integral Calculus

#### Strategy Basis

Similar to other theories, T6 adopts an additive nature to the growth of $\rho$ using integration. Different variables dominate in different parts of the theory, the change continues until $c_5$ finally takes over in lategame due to comparatively slower decay. In response to this change, a variety of T6 strategies are proposed. The activity of a strategy depends on how one appreciates the variable strength during a publication, ranging from active T6<red>No</red><blue>C34</blue><yellow>Mod</yellow> strategy to idle univariable autobuy strategies.

#### Active Strategies

Caption: T6<red>No</red><blue>C34</blue><yellow>Mod</yellow>;
Class: strat_split;

|   |   |
| - | - |
| $q_1$ | Buy if $q_1$ cost $\times (7 +$ lvl % $10) <$ min$\left(q_2,r_2,c_5\right)$ cost |
| $q_2$ | CHECK |
| $r_1$ | Buy if $r_1$ cost $\times (5 +$ lvl % $10) <$ min$\left(q_2,r_2,c_5\right)$ cost |
| $r_2$ | CHECK |
| $c_1$ | Buy if $c_1$ cost $\times (7 +$ lvl % $10) < c_2$ cost |
| $c_2$ | Buy if $q_1$ cost $\times c_2$ ratio\* $<$ min$\left(q_2,r_2,c_5\right)$ cost |
| $c_3$ | REDX |
| $c_4$ | REDX |
| $c_5$ | CHECK |
| | [FOOT;]$c_2$ ratio $=\frac{c_5 * r}{c_1^{1.15} * c_2}$ |

Caption: T6<blue>C125</blue><yellow>Mod</yellow><red>Stop</red><blue>C12</blue>;
Class: strat_split;

| INVIS | Before specified rho | After specified rho |
| ----- | -------------------- | ------------------- |
| $q_1$ | | Buy if $q_1$ cost $\times (7 +$ lvl % $10) <$ min$\left(q_2,r_2,c_5\right)$ cost |
| $q_2$ | | CHECK |
| $r_1$ | | Buy if $r_1$ cost $< \frac{1}{5}$ min$\left(q_2,r_2,c_5\right)$ cost |
| $r_2$ | | CHECK |
| $c_1$ | Buy if $c_1$ cost $< \frac{1}{5}$ min$\left(q_2,r_2,c_5\right)$ cost | REDX |
| $c_2$ | CHECK | REDX |
| $c_3$ | | REDX |
| $c_4$ | | REDX |
| $c_5$ | | CHECK |

#### Active-Idle Strategy Pairs

Caption: T6<blue>C125</blue><yellow>d</yellow>, T6<blue>C125</blue>, T6<blue>C12</blue><yellow>d</yellow>, T6<blue>C12</blue>;
Class: strat_split;

| INVIS | T6<blue>C125</blue>, T6<blue>C12</blue> | T6<blue>C125</blue><yellow>d</yellow>, T6<blue>C12</blue><yellow>d</yellow> |
| ----- | - | - |
| $q_1$ | CHECK | Buy if $q_1$ cost $<\frac{1}{10} q_2$ cost |
| $q_2$ | | CHECK |
| $r_1$ | CHECK | Buy if $r_1$ cost $<\frac{1}{10} r_2$ cost |
| $r_2$ | | CHECK |
| $c_1$ | CHECK | Buy if $c_1$ cost $<\frac{1}{10}$ min$\left(c_2,c_5\right)$ cost |
| $c_2$ | | CHECK |
| $c_5$ | | [class="dashed_b";]CHECK<br>(T6<blue>C125</blue><yellow>d</yellow>, T6<blue>C125</blue>) |
| ROWSPAN | | REDX<br>(T6<blue>C12</blue><yellow>d</yellow>, T6<blue>C12</blue>) |
| Other Variables | | REDX |

Caption: T6<blue>C5</blue><yellow>Mod</yellow>, T6<blue>C5</blue>;
Class: strat_split;

| INVIS | T6<blue>C5</blue> | T6<blue>C5</blue><yellow>Mod</yellow> |
| ----- | - | - |
| $q_1$ | CHECK | Buy if $q_1$ cost $\times (7+$ lvl % $10) <$ min$\left(q_2,r_2,c_5\right)$ cost |
| $q_2$ | | CHECK |
| $r_1$ | CHECK | Buy if $r_1$ cost $<\frac{1}{5}$ min$\left(q_2,r_2,c_5\right)$ cost |
| $r_2$ | | CHECK |
| $c_5$ | | CHECK |
| Other Variables | | REDX |

Caption: T6<blue>C4</blue><yellow>d</yellow>, T6<blue>C4</blue>;
Class: strat_split;

| INVIS | T6<blue>C4</blue> | T6<blue>C4</blue><yellow>d</yellow> |
| ----- | - | - |
| $q_1$ | CHECK | Buy if $q_1$ cost $<\frac{1}{5}$ min$\left(q_2,r_2,c_4\right)$ cost |
| $q_2$ | | CHECK |
| $r_1$ | CHECK | Buy if $r_1$ cost $<\frac{1}{5}$ min$\left(q_2,r_2,c_4\right)$ cost |
| $r_2$ | | CHECK |
| $c_4$ | | CHECK |
| Other Variables | | REDX |

Caption: T6<blue>C3</blue><yellow>d</yellow>, T6<blue>C3</blue>;
Class: strat_split;

| INVIS | T6<blue>C3</blue> | T6<blue>C3</blue><yellow>d</yellow> |
| ----- | - | - |
| $q_1$ | CHECK | Buy if $q_1$ cost $<\frac{1}{5}$ min$\left(q_2,c_3\right)$ cost |
| $q_2$ | | CHECK |
| $c_4$ | | CHECK |
| Other Variables | | REDX |

#### Hybrid Strategies

Caption: Hybrid Strategies;
Class: strat_split;

| INVIS | <orange>Stage 1</orange><br>(indicated <green>xexxx</green>) | <orange>Stage 2</orange><br>(Before Recovery) | <orange>Stage 3</orange><br>(After Recovery) |
| ----- | - | - | - |
| T6<blue>C125</blue><red>Stop</red><blue>C12</blue> | T6<blue>C125</blue> | | T6<blue>C5</blue> |
| T6<blue>C125</blue><yellow>Mod</yellow><red>Stop</red><blue>C12</blue><green>RcvI</green> | T6<blue>C125</blue> | T6<blue>C5</blue> | T6<blue>C5</blue><yellow>Mod</yellow> |
| T6<blue>C5</blue><yellow>Mod</yellow><green>RcvI</green> | | T6<blue>C5</blue> | T6<blue>C5</blue><yellow>Mod</yellow> |
| | | | [FOOT;]For the strategies listed, refer to te respective strategies listed above. |

### Theory 7: Numerical Methods

#### Active-Idle Strategy Pairs

Caption: T7<red>No</red><blue>C12</blue><yellow>d</yellow>, T7<red>No</red><blue>C12</blue>;
Class: strat_split;

| INVIS | T7<red>No</red><blue>C12</blue> | T7<red>No</red><blue>C12</blue><yellow>d</yellow> | 
| ----- | ------------------------------- | ------------------------------------------------- |
| $q_1$ | CHECK | Buy if $q_1$ cost $<\frac{1}{4} c_6$ cost |
| $c_1$ | REDX | Buy if $c_1$ cost $\times (10+$ lvl % $10) <c_2$ cost |
| $c_2$ | REDX | Buy if $c_2$ cost $\times c_2$ ratio\* $< c_6$ cost |
| $c_3$ | CHECK | Buy if $c_3$ cost $<\frac{1}{10} c_6$ cost |
| $c_4$ | CHECK | Buy if $c_4$ cost $<\frac{1}{10} c_6$ cost |
| $c_5$ | CHECK | Buy if $c_5$ cost $<\frac{1}{4} c_6$ cost |
| $c_6$ | | CHECK |

Class: strat_split;
Caption: $c_2$ ratio\*;

| Publication $\rho$ | $c_2$ ratio\* |
| ------------------ | ------------- |
| e100 - e175 | 100 |
| e175 - e250 | 10 |
| e250 - e275 | 20 |
| e250 - e300 | 50 |
| More than e300 | REDX |

Caption: T7<blue>C3</blue><yellow>d</yellow>, T7<blue>C3</blue>;
Class: strat_split;

| INVIS | T7<blue>C3</blue> | T7<blue>C3</blue><yellow>d</yellow> |
| ----- | ----------------- | ----------------------------------- |
| $q_1$ | CHECK | Buy if $q_1$ cost $<\frac{1}{10} c_3$ cost |
| $c_3$ | | CHECK |
| Other Variables | | REDX |

Caption: T7<blue>C12</blue><yellow>d</yellow>, T7<blue>C12</blue>;
Class: strat_split;

| INVIS | T7<blue>C12</blue> | T7<blue>C12</blue><yellow>d</yellow> |
| ----- | ----------------- | ----------------------------------- |
| $q_1$ | CHECK | Buy if $q_1$ cost $<\frac{1}{10} c_2$ cost |
| $c_1$ | CHECK | Buy if $c_1$ cost $<\frac{1}{8} c_2$ cost |
| $c_2$ | | CHECK |
| Other Variables | | REDX |

#### Idle Strategies

T7<blue>C456</blue> — Autobuy $q_1$, $c_4$, $c_5$, $c_6$ only
T7<blue>C56</blue> — Autobuy $q_1$, $c_5$, $c_6$ only
T7 — Autobuy all

### Theory 8: Chaos Theory

#### Active Strategies

Caption: T8<yellow>Mod</yellow><orange>Reset</orange>, T8<red>No</red><blue>C3</blue><yellow>Mod</yellow><orange>Reset</orange>, T8<red>No</red><blue>C5</blue><yellow>Mod</yellow><orange>Reset</orange>;
Class: strat_split;

| INVIS | T8<yellow>Mod</yellow><orange>Reset</orange> | T8<red>No</red><blue>C3</blue><yellow>Mod</yellow><orange>Reset</orange> | T8<red>No</red><blue>C5</blue><yellow>Mod</yellow><orange>Reset</orange> |
| ----- | -------------------------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------- |
| $c_1$ | | | Buy if $c_1$ cost $\times (10 + $ lvl % $10) / 2 <$ min$\left(c_2,c_4\right)$ cost |
| $c_2$ | | | CHECK |
| $c_3$ | Buy if $c_3$ cost $<\frac{2}{5}$ min$\left(c_2,c_4\right)$ cost | REDX | Buy if $c_3$ cost $<\frac{2}{5}$ min$\left(c_2,c_4\right)$ cost
| $c_4$ | | | CHECK |
| $c_5$ | | Buy if $c_5$ cost $<\frac{2}{5}$ min$\left(c_2,c_4\right)$ cost | REDX
| Milestone Reset | | | Remove and add 1 level of 1<sup>st</sup> milestone every 34 seconds. |

<u>T8<yellow>Mod</yellow><orange>Reset</orange></u>

Since the value of $\dot{\rho}$ highly depends on the position of the particle, the goal of resetting a particle is to allow the maximum average $\dot{\rho}$. By exploring the relationship of average $\dot{\rho}$ and time elapsed from the start with assistance of a plotted graph, one could conclude that the highest average $\dot{\rho}$ was achieved from 0 to tick 334 (see graph below), which corresponds to approximately 34 seconds. Hence, a strategy of <u>allowing the particle to travel from the mentioned interval, i.e. the first 34 seconds, repeatedly</u> in a publication was proposed to achieve maximum average $\dot{\rho}$. The particle reset was performed by removing and immediately adding back the 1<sup>st</sup> milestone, i.e. changing the attractors. The reset strategy starts at e40 and continues indefinitely due to the benefits associated lasting permanently even at late game.

![T8 Average ρ dot with Rössler Attractor from Start](/images/t8_rossler_rate_graph.png)

|   |   |
| - | - |
|   | [FOOT;] T8: Average $\dot{\rho}$ in Rössler Attractor from Start |

When executing, remove and re-add the 1<sup>st</sup> milestone every 34 seconds (resetting Rössler attractor positions).

Caption: T8<yellow>Mod</yellow>, T8<red>No</red><blue>C35</blue><yellow>Mod</yellow>;
Class: strat_split;

| INVIS | T8<yellow>Mod</yellow> | T8<red>No</red><blue>C35</blue><yellow>Mod</yellow> |
| ----- | ---------------------- | --------------------------------------------------- |
| $c_1$ | | Buy if $c_1$ cost $\times (10 + $ lvl % $10) / 2 <$ min$\left(c_2,c_4\right)$ cost |
| $c_2$ | | CHECK |
| $c_3$ | Buy if $c_3$ cost $< \frac{2}{5}$ min$\left(c_2,c_4\right)$ cost | REDX |
| $c_4$ | | CHECK |
| $c_5$ | Buy if $c_5$ cost $< \frac{1}{4}$ min$\left(c_2,c_4\right)$ cost | REDX |

#### T8<red>No</red><blue>C3</blue><yellow>d</yellow><orange>SingleMS</orange><green>0</green>, T8<red>No</red><blue>C3</blue><yellow>d</yellow><orange>SingleMS</orange><green>2</green>

caption: T8<red>No</red><blue>C3</blue><yellow>d</yellow><orange>SingleMS</orange><green>0</green>, T8<red>No</red><blue>C3</blue><yellow>d</yellow><orange>SingleMS</orange><green>2</green>;
Class: strat_split;

| | |
| - | - |
| $c_1$ |  Buy if $c_1$ cost $<\frac{1}{10}$ min$\left(c_2,c_4\right)$ cost |
| $c_2$ | CHECK |
| $c_3$ | REDX |
| $c_4$ | CHECK |
| $c_5$ | CHECK |

T8<red>No</red><blue>C3</blue><yellow>d</yellow><orange>SingleMS</orange><green>0</green> occurs between e50-e60 $\tau$ and terminates due to the rising power of $c_4$ and obtaining the 3<sup>rd</sup> milestone.
T8<red>No</red><blue>C3</blue><yellow>d</yellow><orange>SingleMS</orange><green>2</green> occurs between e55-e76 $\tau$ and terminates due to the rising power of $c_4$ resulting in the discontinued buying of $c_5$.

caption: T8<red>No</red><blue>C3</blue><yellow>d</yellow><orange>SingleMS</orange><green>0</green>, T8<red>No</red><blue>C3</blue><yellow>d</yellow><orange>SingleMS</orange><green>2</green>;
class: strat_split;

| INVIS | T8<red>No</red><blue>C3</blue><yellow>d</yellow><orange>SingleMS</orange><green>0</green> | T8<red>No</red><blue>C3</blue><yellow>d</yellow><orange>SingleMS</orange><green>2</green> |
| - | - | - |
| <orange>Stage 1</orange> | 2/0/0/0 | 0/0/2/0 OR 0/0/3/0 |
| <orange>Stage 2</orange> | 0/0/0/X | 0/0/0/X |
| | | [FOOT;]Swap from <orange>Stage 1</orange> to <orange>Stage 2</orange> at the $\rho$ provided by the sim. |

#### Active-Idle Strategy Pairs

Caption: T8<red>No</red><blue>C3</blue><yellow>d</yellow>, T8<red>No</red><blue>C3</blue><yellow>d2</yellow>, T8<red>No</red><blue>C3</blue>, T8<red>No</red><blue>C5</blue><yellow>d</yellow>, T8<red>No</red><blue>C5</blue>, T8<red>No</red><blue>C35</blue><yellow>d</yellow>, T8<red>No</red><blue>C35</blue>;
Class: strat_split;

| INVIS | T8<red>No</red><blue>C3</blue><yellow>d</yellow>, T8<red>No</red><blue>C3</blue><yellow>d2</yellow>, T8<red>No</red><blue>C3</blue> | T8<red>No</red><blue>C5</blue><yellow>d</yellow>, T8<red>No</red><blue>C5</blue> | T8<red>No</red><blue>C35</blue><yellow>d</yellow>, T8<red>No</red><blue>C35</blue> |
| - | - | - | - |
| $c_1$ | | | [class="dashed_b";]Buy if $c_1$ cost $<\frac{1}{10}$ min$\left(c_2,c_4\right)$ cost<br>(T8<red>No</red><blue>C3</blue><yellow>d</yellow>, T8<red>No</red><blue>C3</blue><yellow>d2</yellow>, T8<red>No</red><blue>C5</blue><yellow>d</yellow>, T8<red>No</red><blue>C35</blue><yellow>d</yellow>) |
| ROWSPAN | | | CHECK<br>(T8<red>No</red><blue>C3</blue>, T8<red>No</red><blue>C5</blue>, T8<red>No</red><blue>C35</blue>) |
| $c_2$ | | | CHECK |
| $c_3$ | REDX | CHECK | REDX |
| $c_4$ | | | CHECK |
| $c_5$ | [class="dashed_b";]Buy if $c_5$ cost $< \frac{1}{4}$ min$\left(c_2,c_4\right)$<br>(T8<red>No</red><blue>C3</blue><yellow>d2</yellow>) | CHECK | REDX |
| ROWSPAN | CHECK<br>(T8<red>No</red><blue>C3</blue>, T8<red>No</red><blue>C3</blue><yellow>d</yellow>) | ROWSPAN | ROWSPAN |

#### Semi-Idle Strategies

Caption: T8<light-blue>MC</light-blue>;
Class: strat_split;
Header rows: 2;

| INVIS | | | Pub. Multi. |
| - | - | - | - |
| ROWSPAN | Less than 1.6 | 1.6 - 2.3 | More than 2.3 |
| $c_1$ | CHECK | | REDX |
| $c_2$ | | | CHECK |
| $c_3$ | | CHECK | REDX |
| $c_4$ | | | CHECK |
| $c_5$ | | | CHECK |

T8 — Autobuy all

## Custom Theories

### WSP: Weierstraß Sine Product

Caption: WSP<yellow>Mod</yellow>, WSP<red>Stop</red><blue>C1</blue>;
Class: strat_split;

| INVIS   | First 15 seconds | Rest of Publication |
| ------- | ---------------- | ------------------- |
| $q_1$   | CHECK   | [class="dashed_b";]Buy if $q_1$ cost $\times (6+$ lvl % $10) <$ min$\left(q_2,n,c_2\right)$ cost<br>(WSP<yellow>Mod</yellow>) |
| ROWSPAN | ROWSPAN | CHECK<br>(WSP<red>Stop</red><blue>C1</blue>) |
| $q_2$   | | CHECK |
| $n$     | | CHECK |
| $c_1$   | CHECK   | Buy if $c_1$ cost $\times c_1$ ratio\* $<$ min$\left(q_2,n,c_2\right)$ cost |
| $c_2$   | | CHECK |

Caption: $c_1$ ratio\*;
Class: strat_split;

| $\rho$ | WSP<yellow>Mod</yellow> | WSP<red>Stop</red><blue>C1</blue> |
| ------ | ----------------------- | --------------------------------- |
| Less than e25  | CHECK   | CHECK   |
| e25 - e40      | 3       | ROWSPAN |
| e40 - e200     | 10      | ROWSPAN |
| e200 - e400    | 50      | ROWSPAN |
| e400 - e450    | 1,000   | ROWSPAN |
| e450 - e700    | ROWSPAN | REDX    |
| More than e700 | REDX    | ROWSPAN |

WSP<green>PT</green> — Altering publication points by following a publication table to reduce overall completion time of the theory to e600 $\tau$
WSP<yellow>Mod</yellow><green>RcvI</green> — WSP<red>Stop</red><blue>C1</blue> before recovery, WSP<yellow>Mod</yellow> after recovery
WSP — Autobuy all

### SL: Sequential Limits

#### Strategies Summary

[TODO: Fix this rowspan merge bug.]

Caption: SL<orange>MS</orange><yellow>Mod</yellow><light-blue>MC</light-blue>, SL<orange>MS</orange><light-blue>MC</light-blue>, SL<yellow>Mod</yellow>, SL;
Class: strat_split;

| INVIS   | <orange>Stage 1</orange><br>(Pub. Multi. < 4) | <orange>Stage 2</orange><br>(Pub. Multi. 4-7.5) | <orange>Stage 3</orange><br>(Pub. Multi. > 7.5) |
| ------- | - | - | - |
| $a_1$ | [class="dashed_b";] Buy if $a_1$ cost $\times 2 ($lvl % $3)$ $< a_2$ cost<br>(SL<yellow>Mod</yellow>) | REDX<br>(SL<light-blue>MC</light-blue>) | REDX<br>(SL<light-blue>MC</light-blue>) |
| ROWSPAN | CHECK<br>(SL) | ROWSPAN | ROWSPAN |
| $a_2$ | CHECK | ROWSPAN | ROWSPAN |
| $b_1$ | | [class="dashed_b";] Buy if $b_1$ cost $\times ($ lvl % $4)$ $< b_2$ cost<br>(SL<yellow>Mod</yellow>) | ROWSPAN |
| ROWSPAN | | CHECK<br>(SL) | ROWSPAN |
| $b_2$ | | CHECK | ROWSPAN |

SL<yellow>Mod</yellow>, SL — Continue purchasing $a_1$, $a_2$, $b_1$, $b_2$ throughout publication.

#### Milestone Swap (<orange>MS</orange>)

Similar to T2, SL progresses with the aid of different milestones that have different impacts on the equations of SL. With exploration of different milestones, one can conclude the effect of each of the milestones.

Class: strat_left;

|                          |                              |                                                                                     |
| ------------------------ | ---------------------------- | ----------------------------------------------------------------------------------- |
| 1<sup>st</sup> Milestone | Increases $\rho_2$ exponent. | Increases $\rho$ <u>instantaneously</u>.                                            |
| 2<sup>nd</sup> Milestone | Increases $\dot{\rho_2}$.    | Increases $\rho_2$.<br>Amplifies $\rho$ increase in <orange>Stage 3</orange>.       |
| 3<sup>rd</sup> Milestone | Increases $b_1$ exponent.    | Increases $\dot{\rho_3}$, $\rho_3$.<br>Increases $\rho$ <u>gradually over time</u>. |
| 4<sup>th</sup> Milestone | Increases $b_2$ exponent.    | Increases $\dot{\rho_3}$, $\rho_3$.<br>Increases $\rho$ <u>gradually over time</u>. |

With the first two milestones affecting $\rho$ instantaneously and the last two milestones affecting $\rho$ gradually over time, one would like to maximize the benefits from both sides by swapping between milestones. By striking a balance between the time used in the instantaneous phase and gradual phase, one can benefit maximally from the advantage on both sides. Milestone swapping terminates at e300$\rho$ when all milestone points are allocated in all available milestone slots.

Caption: Milestone Swap Stages;
Class: breakdown;

| Stage   | Milestone Priority | Effect                             |
| ------- | ------------------ | ---------------------------------- |
| <orange>Stage 1</orange> | 4 → 3 → 1 → 2      | Boost $e-\gamma$                   |
| <orange>Stage 2</orange> | 2 → 1 → 4 → 3      | Boost $\dot{\rho_2}$               |
| <orange>Stage 3</orange> | 1 → 2 → 4 → 3      | $\rho$ gain via. $\rho_2$ exponent |

<u>Milestone Swap Criteria</u>

1. Swap to next stage if $\rho \times$ $\rho$ ratio\* $ < \min{\left(b_1, b_2\right)}$ cost;</br>**OR**
2. Swap to <orange>Stage 3</orange> directly until publishing if Pub. Multi. $> 4.5$.

Caption: $\rho$ ratio*;
Class: breakdown;

| $\rho$      | <orange>Stage 1</orange> to <orange>Stage 2</orange> | <orange>Stage 2</orange> to <orange>Stage 3</orange> | <orange>Stage 3</orange> to <orange>Stage 1</orange> |
| ----------- | -------------- | -------------- | -------------- |
| e25 - e50   | 5   | 4    | 1    |
| e50 - e75   | 7   | 6    | 1    |
| e75 - e100  | 12  | 10   | 1    |
| e100 - e150 | 20  | 15   | 1    |
| e150 - e175 | 8   | 6    | 1    |
| e175 - e200 | 1.5 | 1    | SKIP |
| e200 - e275 | 3   | SKIP | 1    |
| e275 - e300 | 2   | SKIP | 1    |

### EF: Euler's Formula

Caption: EF<yellow>Mod</yellow>;
Class: strat_split;

| INVIS | Before Recovery | After Recovery |
| ----- | --------------- | -------------- |
| $\dot{t}$ | | CHECK |
| $q_1$     | | Buy if $q_1$ cost $\times (10+$ lvl % $10) < q_2$ cost |
| $q_2$     | | CHECK |
| $b_1$, $b_2$<br>(Select Appicable) | CHECK   | Buy if $b_1$, $b_2$ cost $<\frac{1}{5} a_2$ cost\* |
| $c_1$, $c_2$<br>(Select Appicable) | ROWSPAN | Buy if $c_1$, $c_2$ cost $<\frac{1}{5} a_3$ cost\*\* |
| $a_1$     | | Buy if $a_1$ cost $\times (4+\frac{1}{2}\times$ lvl % $10) < q_2$ cost |
| $a_2$     | | CHECK |
| $a_3$     | | CHECK |
| | | [FOOT;]\*If $a_2$ is not unlocked, ✔️ $b_1$, $b_2$. |
| | | [FOOT;]\*\*If $a_3$ is not unlocked, ✔️ $c_1$, $c_2$. |

Caption: EF<yellow>Mod</yellow><green>Stage</green>;
Class: strat_split;

| INVIS | <orange>Stage 1</orange><br>(Before Recovery) | <orange>Stage 2</orange><br>(After Recovery) | <orange>Stage 3</orange><br>(If $a_2$ lvl $\geqslant$ Last strong $a_2$\*\*\*) |
| ----- | - | - | - |
| $\dot{t}$ | | | CHECK |
| $q_1$     | | | Buy if $q_1$ cost $\times (10+$ lvl % $10) < q_2$ cost |
| $q_2$     | | | CHECK |
| $b_1$, $b_2$<br>(Select Appicable) | CHECK   | | [class="dashed_b";]Buy if\*<div style="text-align:left;">(1a) $b_1$, $b_2$ cost $<\frac{1}{5}$ Last $a_2$ lvl cost; **AND**</br>(1b) $b_1$, $b_2$ cost $<\frac{1}{2} a_2$ cost; |
| ROWSPAN                            | ROWSPAN | **OR**<div style="text-align:left;">(2) $b_1$, $b_2$ cost $<\frac{1}{5}$ Last strong $a_2$\*\*\* lvl cost. |
| $c_1$, $c_2$<br>(Select Appicable) | ROWSPAN | | Buy if\*\*<div style="text-align:left;">(1) $c_1$, $c_2$ cost $<\frac{1}{5}$ Last $a_3$ lvl cost; **AND**</br>(2) $c_1$, $c_2$ cost $<\frac{4}{5} a_3$ cost. |
| $a_1$     | | | Buy if $a_1$ cost $\times (4+\frac{1}{2}\times$ lvl % $10) < q_2$ cost |
| $a_2$     | CHECK | | Buy if $b_1$ cost $<\frac{1}{5} a_2$ cost |
| $a_3$     | | | CHECK |
| | | [FOOT;]\*If $a_2$ is not unlocked, ✔️ $b_1$, $b_2$. |
| | | [FOOT;]\*\*If $a_3$ is not unlocked, ✔️ $c_1$, $c_2$. |
| | | [FOOT;]\*\*\*"Last strong $a_2$" refers to the last $a_2$ level in <u>which $a_2$ lvl % 10 = 1.</u> |

Caption: EF<red>Stop</red><blue>Q1BXCX</blue>, EF<yellow>d</yellow>;
Class: strat_split;

| INVIS | Before Recovery | After Recovery |
| ----- | --------------- | -------------- |
| $\dot{t}$ | | CHECK |
| $q_1$     | [class="dashed_b";]CHECK<br>(EF<red>Stop</red><blue>Q1BXCX</blue>) | [class="dashed_b";]REDX<br>(EF<red>Stop</red><blue>Q1BXCX</blue>) |
| ROWSPAN   | | Buy if $q_1$ cost $<\frac{1}{10} q_2$ cost<br>(EF<yellow>d</yellow>) |
| $q_2$     | | CHECK |
| $b_1$     | CHECK   | REDX    |
| $b_2$     | ROWSPAN | ROWSPAN |
| $c_1$     | ROWSPAN | ROWSPAN |
| $c_2$     | ROWSPAN | ROWSPAN |
| $a_1$     | | [class="dashed_b";]CHECK<br>(EF<red>Stop</red><blue>Q1BXCX</blue>) |
| ROWSPAN   | | Buy if $a_1$ cost $<\frac{2}{5} q_2$ cost<br>(EF<yellow>d</yellow>) |
| $a_2$     | | CHECK |
| $a_3$     | | CHECK |

EF  — Autobuy all

### CSR2: Convergents to √2

#### Strategies Summary

Caption: CSR2<yellow>Mod</yellow>, CSR2<yellow>d</yellow>;
Class: strat_split;

| INVIS | CSR2<yellow>Mod</yellow> | CSR2<yellow>d</yellow> | CSR2 |
| ----- | ------------------------ | ---------------------- | ---- |
| $q_1$ | Buy if $q_1$ cost $\times (7+$ lvl % $10) <$ min$\left(q_2,n,c_2\right)$ cost | Buy if $q_1$ cost $<\frac{1}{10}\times$ min$\left(q_2,n,c_2\right)$ cost | CHECK |
| $q_2$ | | | CHECK<br>(3<sup>rd</sup> Priority) |
| $c_1$ | Buy if $c_1$ cost $\times (15+$ lvl % $10) <$ min$\left(q_2,n,c_2\right)$ cost | Buy if $c_1$ cost $<\frac{1}{10}\times$ min$\left(q_2,n,c_2\right)$ cost | CHECK |
| $n$   | | | CHECK<br>(2<sup>nd</sup> Priority) |
| $c_2$ | | | CHECK<br>(1<sup>st</sup> Priority) |

For CSR2<yellow>Mod</yellow>, sim v3.0 will present the result as CSR2<yellow>Mod</yellow> <light-blue>x.xx</light-blue>. The <light-blue>x.xx</light-blue> part was the starting point of coast. It mimics the function of [<light-blue>Coast</light-blue> strategy](#coast-strategy) and will not be repeated here.

CSR2<green>PT</green> — Altering publication points by following a publication table to reduce overall completion time of the theory to e600 $\tau$

#### Milestone Swap (<orange>MS</orange>)

For CSR2, there are three milestones one can put their milestone points into. With exploration of different milestones, one can conclude the effect of each of the milestones into two main categories.

Class: strat_left;

|                          |                           |                                                                      |
| ------------------------ | ------------------------- | -------------------------------------------------------------------- |
| 1<sup>st</sup> Milestone | Increases $q_1$ exponent. | Increases $\dot{\rho}$ <u>instantaneously</u>.                       |
| 2<sup>nd</sup> Milestone | Adds $c_2$.               | Increases $\dot{q}$.<br>Increases $\rho$ <u>gradually over time</u>. |
| 3<sup>rd</sup> Milestone | Increases $c_2$ exponent. | Increases $\dot{q}$.<br>Increases $\rho$ <u>gradually over time</u>. |

With the first milestone affecting $\rho$ instantaneously and the last two milestones affecting $\rho$ gradually over time, one would like to maximize the benefits from both sides by milestone swapping. However, different from SL, the stacked $q$ during swapping is permanent in the same publication and hence $q$ can be gradually stacked. Milestone swapping terminates at e500$\rho$ when all milestone points are allocated in all available milestone slots.

Caption: Milestone Swap Stages;
Class: breakdown;

| Stage                    | Milestone Priority | Effect             |
| ------------------------ | ------------------ | ------------------ |
| <orange>Stage 1</orange> | 2 → 3 → 1          | Boost $\dot{q}$    |
| <orange>Stage 2</orange> | 1 → 2 → 3          | Boost $\dot{\rho}$ |

<u>Milestone Swap Criteria</u>

Start the publication at <orange>Stage 1</orange>. Swap to <orange>Stage 2</orange> if

1. <u>Current</u> $\rho\times\rho$ ratio\* $< \min{\left(c_2, 2\times n\right)}$ cost;</br>**OR**
2. <u>Current</u> $\rho < \frac{1}{2} q_2$ cost after recovery.

Swap back to <orange>Stage 1</orange> if the criteria is no longer satisfied.

Caption: $\rho$ ratio\*;
Class: breakdown;

| Publication $\rho$ | $\rho$ ratio\* |
| ------------------ | ------------- |
| Less than e45      | Close to 1    |
| e45 - e80          | 4             |
| e80 - e115         | 8             |
| e115 - e220        | 20            |
| e220 - e500        | 40            |

### FI: Fractional Integration

#### Strategy Basis

There are a total of 8 strategies made up for FI at the current moment. To simplify the interpretation of the strategy name, the strategies can be categorized using three actions listed below with the aid of a table:

1) <yellow>Mod</yellow> Strategy (Mod Chase)
2) <orange>MS</orange> Strategy (Milestone Swapping)
3) <orange>SingleMS</orange> Strategy (Single-Time Permanent Milestone Swapping)

<table>
  <thead style="font-weight: normal;">
    <tr>
      <th class="invisible"></th>
      <th style="border: 3px solid black;border-bottom: 5px solid black;border-right: 3px dashed black;vertical-align:middle;text-align: center;background-color: var(--palette-fill-table-headers-neutral);"><orange>SingleMS</orange> needed</th>
      <th style="border: 3px solid black;border-bottom: 5px solid black;border-left: 3px dashed black;vertical-align:middle;text-align: center;background-color: var(--palette-fill-table-headers-neutral);"><orange>SingleMS</orange> NOT needed</th>
      <th class="invisible"></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="2" style="border-bottom: 3px dashed var(--palette-fill-table-headers-neutral);border-right: 5px solid black;border-left: 3px solid black;border-top: 3px solid black;vertical-align:middle;text-align: center;background-color: var(--palette-fill-table-headers-neutral);"><orange>MS</orange> needed</th>
      <td style="border: 3px dashed var(--palette-fill-table-headers-neutral);border-left: 3px solid black;vertical-align:middle;text-align: center;">FI<orange>MS</orange><yellow>Mod</yellow><orange>SingleMS</orange></td>
      <td style="border: 3px dashed var(--palette-fill-table-headers-neutral);border-right: 3px solid black;vertical-align:middle;text-align: center;">FI<orange>MS</orange><yellow>Mod</yellow></td>
      <th style="border: 3px solid black;border-left: 5px solid black;border-bottom: 3px dashed black;vertical-align:middle;text-align: center;background-color: var(--palette-fill-table-headers-neutral);"><yellow>Mod</yellow> needed</th>
    </tr>
    <tr>
      <td style="border: 3px dashed var(--palette-fill-table-headers-neutral);border-left: 3px solid black;vertical-align:middle;text-align: center;">FI<orange>MS</orange><orange>SingleMS</orange></td>
      <td style="border: 3px dashed var(--palette-fill-table-headers-neutral);border-right: 3px solid black;vertical-align:middle;text-align: center;">FI<orange>MS</orange></td>
      <th style="border: 3px solid black;border-left: 5px solid black;border-bottom: 3px dashed black;border-top: 3px dashed black;vertical-align:middle;text-align: center;background-color: var(--palette-fill-table-headers-neutral);"><yellow>Mod</yellow> NOT needed</th>
    </tr>
    <tr>
      <th rowspan="2" style="border: 3px dashed var(--palette-fill-table-headers-neutral);border-right: 5px solid black;border-left: 3px solid black;border-bottom: 3px solid black;vertical-align:middle;text-align: center;background-color: var(--palette-fill-table-headers-neutral);"><orange>MS</orange> NOT needed</th>
      <td style="border: 3px dashed var(--palette-fill-table-headers-neutral);border-left: 3px solid black;vertical-align:middle;text-align: center;">FI<yellow>Mod</yellow><orange>SingleMS</orange></td>
      <td style="border: 3px dashed var(--palette-fill-table-headers-neutral);border-right: 3px solid black;vertical-align:middle;text-align: center;">FI<yellow>Mod</yellow></td>
      <th style="border: 3px solid black;border-left: 5px solid black;border-bottom: 3px dashed black;border-top: 3px dashed black;vertical-align:middle;text-align: center;background-color: var(--palette-fill-table-headers-neutral);"><yellow>Mod</yellow> needed</th>
    </tr>
    <tr>
      <td style="border: 3px dashed var(--palette-fill-table-headers-neutral);border-left: 3px solid black;border-bottom: 3px solid black;vertical-align:middle;text-align: center;">FI<orange>SingleMS</orange></td>
      <td style="border: 3px dashed var(--palette-fill-table-headers-neutral);border-right: 3px solid black;border-bottom: 3px solid black;vertical-align:middle;text-align: center;">FI</td>
      <th style="border: 3px solid black;border-left: 5px solid black;border-top: 3px dashed black;vertical-align:middle;text-align: center;background-color: var(--palette-fill-table-headers-neutral);"><yellow>Mod</yellow> NOT needed</th>
    </tr>
  </tbody>
</table>

Addition of <green>PT</green> may be seen in some strategies, the explanation of <green>PT</green> will be explained in Introduction and hence will not be repeated here.

#### Mod Chase (<yellow>Mod</yellow>)

Caption: FI<yellow>Mod</yellow>, FI;
Class: strat_split;

| INVIS | FI    | FI<yellow>Mod</yellow> |
| ----- | ----- | ---------------------- |
| $q_1$ | CHECK | Buy if $q_1$ cost $\times (1+$ lvl % $23) <$ min$\left(q_2,K,m\right)$ cost |
| $q_2$ |       | CHECK |
| $K$   |       | CHECK |
| $m$   |       | CHECK |
| $n$   | CHECK | Buy if $n$ cost $\times (1+$ lvl % $11) <$ min$\left(q_2,K,m\right)$ cost |

#### Milestone Swap (<orange>MS</orange>)

Similar to some of the other theories, milestone swapping is possible in FI. However, different from the examples we have demonstrated, the underlying reasons/benefits of <orange>MS</orange> in FI is more insidious, in which,

Class: strat_left;

|                          |                           |                                                                            |
| ------------------------ | ------------------------- | -------------------------------------------------------------------------- |
| 2<sup>nd</sup> Milestone | Adds $K$ term.            | Increases $\dot{r}$.<br>Increases $\rho$ <u>gradually over time</u>.  |
| 3<sup>rd</sup> Milestone | Increases $q_1$ exponent. | Increases $\dot{q}$.<br>Increases $\dot{\rho}$ <u>gradually over time</u>. |
| 4<sup>th</sup> Milestone | Adds $m$ and $n$.         | Increases $\dot{\rho}$ <u>instantaneously</u>.                             |

With the 4<sup>th</sup> milestone affecting $\rho$ instantaneously and the 2<sup>nd</sup> and 3<sup>rd</sup> milestones affecting $\dot{\rho}$ gradually over time, this creates a potential room for milestone swapping to receive the benefits of stacked $q$, $m$, and $n$. The gradually stacked $q$ during swapping is permanent in the same publication. Milestone swapping (but NOT Perma Swapping) terminates at e1,188$\rho$ when all milestone points are allocated and the recovery is short enough that <orange>MS</orange> in recovery is no longer worthy.

Caption: Milestone Swap Stages;
Class: breakdown;

| Stage                    | Milestone Priority | Effect             |
| ------------------------ | ------------------ | ------------------ |
| <orange>Stage 1</orange> | 4 → 3              | Boost $m$, $n$     |
| <orange>Stage 2</orange> | 3 → 4              | Boost $\dot{\rho}$ |

<u>Milestone Swap Criteria</u>

Start publication in <orange>Stage 1</orange>.
Swap to <orange>Stage 2</orange> after a $q_2$ purchase.
Swap to <orange>Stage 1</orange> if $q$ has grown to $q$ ratio* of the original $q$ (at swap).

Caption: $q$ ratio*;
Class: breakdown;

| $q_1$ lvl % 23 | $q$ ratio* |
| -------------- | ---------- |
| 1 - 4          | 4          |
| 5 - 9          | 3          |
| 10 - 19        | 2.5        |
| 0, 20 - 22     | 2          |

#### Permanent Milestone Swap (<orange>SingleMS</orange>)

One unique feature about FI is the introduction of Permanent Milestone (Perma). The two permanent milestones in FI are changing of $g(x)$ formula and $\lambda$ formula, which aids the progression of the theory. In most cases, one would prefer using a milestone point into those permanent milestones immediately with $q$ being reset which usually rewards even more than normal milestones in FI, with the exception of one case. The only exception for FI is the 3<sup>rd</sup> level of $g(x)$, where swapping a milestone point into that right after purchasing the permanent milestone at e1,050$\rho$ will NOT benefit the progression of the theory as the 3<sup>rd</sup> level of $g(x)$ performs worse than the 2<sup>nd</sup> level of $g(x)$ until e1,076$\rho$. In response to this, the action of <u>buying the 3<sup>rd</sup> level of $g(x)$ only after e1,076$\rho$</u> was proposed as the strategy FI<orange>SingeMS</orange>.

### FP: Fractal Patterns

#### Strategies Summary

Caption: FP<yellow>Mod</yellow><light-red>Burst</light-red><blue>C1</blue>, FP<yellow>Mod</yellow>, FP;
Class: strat_split;

| INVIS | FP<yellow>Mod</yellow><light-red>Burst</light-red><blue>C1</blue> | FP<yellow>Mod</yellow> | FP |
| ----- | ----------------------------------------------------------- | ---------------------- | -- |
| $\dot{t}$ | | | CHECK |
| $c_1$ | Buy if $c_1$ cost $\times (1+$ lvl % $100) <$ min$\left(c_2,s\right)$ cost\* | Buy if $c_1$ cost $\times (1+$ lvl % $100)$ $< c_2$ cost | CHECK |
| $c_2$ | | | CHECK<br>(FP<yellow>Mod</yellow><light-red>Burst</light-red><blue>C1</blue>: Lower priority) |
| $q_1$ | Buy if $q_1$ cost $\times (1+$ lvl % $10) <$ min$\left(q_2,s\right)$ cost | | CHECK |
| $q_2$ | | | CHECK<br>(FP<yellow>Mod</yellow><light-red>Burst</light-red><blue>C1</blue>: Lower priority) |
| $r_1$ | | | CHECK |
| $n$ | | | CHECK |
| $s$ | | | CHECK<br>(FP<yellow>Mod</yellow><light-red>Burst</light-red><blue>C1</blue>: Higher priority) |
| | | [FOOT;]\*If total cost to $c_1$ lvl 1 mod 100 $<$ min$\left(c_2,s\right)$ cost, ✔️ $c_1$ (<light-red>Burst</light-red>) |

#### Milestone Swap (<orange>MS</orange>)

Similar to some of the other theories, milestone swapping is possible in FP. However, the underlying reasons/benefits of <orange>MS</orange> in FP are self-explanatory by the 5<sup>th</sup> milestone. With this, one can swap the milestone in and out for $q$ growth and $\rho$ growth, respectively, before $s$ is sufficiently large (i.e. $s > 2$) from e700 onward. However, as $s$ becomes larger along the progress, the benefit of milestone swapping becomes less significant. Milestone swapping eventually terminates at around e950$\rho$ when $s > 2$ and when the swap is not worth the effort and time in subsequent recovery.

Caption: Milestone Swap Stages;
Class: breakdown;

| Stage                    | Milestone 5 | Effect       |
| ------------------------ | ----------- | ------------ |
| <orange>Stage 1</orange> | REDX        | Boost $\rho$ |
| <orange>Stage 2</orange> | CHECK       | Boost $q$    |

There is no definite indication/criteria of when to swap, the swap becomes less frequent in a publication. When $s>2$, keep milestone 5 purchased at all times.

###### For more information about the FP milestone swapping strategy, check [here.](/guides/custom-theories/#fp-milestone-swapping-explanation)

### RZ: Riemann Zeta Function

#### Strategies Summary

Caption: RZ<yellow>d</yellow>, RZ;
Class: strat_split;

| INVIS | RZ<yellow>d</yellow> | RZ |
| ----- | -------------------- | -- |
| $c_1$ | CHECK | Buy if $c_1$ lvl $<$ 4 $\times c_2$ lvl + 2\* |
| $c_2$ | | CHECK |
| $w_1$ | CHECK | Buy if $w_1$ cost $< \frac{1}{5}$ min$\left(w_2,w_3\right)$ cost |
| $w_2$ | | CHECK |
| $w_3$ | | CHECK |
| $b$ | CHECK | CHECK<br>(except first 16 seconds) |
| | [FOOT;]\*Buy if $c_1$ lvl $<$ 4 $\times c_2$ lvl + 1, if no milestone point was allocated in 1<sup>st</sup> Milestone |

#### Milestone Swap (<orange>SpiralMS</orange>, <orange>SingleMS</orange>)

If one is a careful observer, one should be able to observe the fact that $\dot{\rho}$ is larger when $\zeta\left(\frac{1}{2}+it\right)$ is closer than 0, while $\dot{\delta}$ is larger when $\zeta'\left(\frac{1}{2}+it\right)$ is larger. In the early game from e50-e400$\rho$, when one does not have sufficient milestone points to allocate into all available positions, it is more ideal to maximize the benefits associated with the aforementioned facts by swapping milestones. The activeness is highly variable from very active RZ<orange>SpiralMS</orange> strategy to less active RZ<orange>SingleMS</orange> strategies.

Caption: Milestone Swap Stages;
Class: breakdown;

| Stage                    | Milestone Priority | Effect               |
| ------------------------ | ------------------ | -------------------- |
| <orange>Stage 1</orange> | 2 → 3 → 1          | Boost $\dot{\delta}$ |
| <orange>Stage 2</orange> | 2 → 1 → 3          | Boost $\dot{\rho}$   |

Caption: Milestone Swap Criteria;
Class: breakdown;

| Stage                    | RZ<orange>SpiralMS</orange> | RZ<yellow>d</yellow><orange>SingleMS</orange>, RZ<orange>SingleMS</orange> |
| ------------------------ | ----------------------------- | -------------------------------------------------------------- |
| <orange>Stage 1</orange> | Otherwise                                       | Start of publication             |
| <orange>Stage 2</orange> | $\zeta\left(\frac{1}{2}+it\right)$ approaches 0 | After $\rho$ provided by the sim |

#### Black Hole Rewind (<green>BH</green><orange>Rewind</orange>, <orange>BH</orange>)

A major unique feature for RZ is the implementation of black hole. Once a black hole is unlocked at e600$\rho$, a black hole can be used to lock the particle at the origin, lock the time and $\zeta'\left(\frac{1}{2}+it\right)$ to the moment the particle reaches the origin. This change allows a constant and rapid growth of $\rho$ by fixing $\zeta\left(\frac{1}{2}+it\right)$ to 0 and $\delta$ by fixing $\zeta'\left(\frac{1}{2}+it\right)$. However, $\zeta'\left(\frac{1}{2}+it\right)$ varies throughout the publication and in some certain places it is higher than the one fixed by the black hole. Hence, a strategy of gaining $\delta$ even more rapidly by <u>allowing the particle to repeatedly travel through a short segment with higher local $\zeta'\left(\frac{1}{2}+it\right)$</u> was proposed. Once sufficient $\delta$ is gained to buy the required $w_1$ level, the normal fix by black hole resumes and allows $\rho$ to grow.

1. Progress through the publication as normal.
2. Once the $t$ provided by the sim is reached, use black hole to rewind.
3. Release the black hole manually.
4. Repeat until the required $w_1$ level is bought.

### MF: Magnetic Fields

#### Reset Coast (<green>RC</green>)

Caption: MF<green>RC</green>
Class: strat_split;

| INVIS | Before <green>RC</green> | After <green>RC</green> |
| ----- | ------------------------ | ----------------------- |
| $c_1$ | Follow buying criteria in strategies | Buy if $c_1$ cost $< \frac{1}{2}$ Reset Cost\* |
| $c_2$ | CHECK | Buy if $c_2$ cost $<$ Reset Cost\* |
| $a_1$ | Follow buying criteria in strategies | Buy if $\delta$ cost $< \frac{1}{10}$ Reset Cost\* |
| $a_2$ | CHECK | Buy if $a_2$ cost $<$ Reset Cost\* |
| $\delta$ | Follow buying criteria in strategies | Buy if $\delta$ cost $<$ Reset Cost\* |
| | | [FOOT;]\*Reset Cost = Total cost of $v_1 + v_2 + v_3 + v_4$ for a reset |

#### Depth (<light-blue>Depth: x</light-blue>)

The setting of depth has no influence on the strategy of a MF publication, it is a setting only for the sim to be reminded when to start brute-forcing the strategies (i.e., testing each variable purchase, compare the efficiency of each purchase, and provide a result that is the most optimized).

Class: newwords;

| Depth | Brute Force Starting Point |
| ----- | -------------------------- |
| 0     | None (No brute force)      |
| 1     | e8 before recovery         |
| 2     | e15 before recovery        |
| 3     | e25 before recovery        |
| 4     | e35 before recovery        |
| 5     | e45 before recovery        |

#### Doubling Chase (<yellow>dx</yellow>, <dark-green>Variant</dark-green><yellow>dxdxdx</yellow>)

Caption: MF<yellow>d</yellow>, MF<yellow>d2</yellow>, MF<yellow>d3</yellow>, MF<dark-green>Variant</dark-green><yellow>dxdxdx</yellow>
Class: strat_split;

| INVIS | MF<yellow>d</yellow> | MF<yellow>d2</yellow> | MF<yellow>d3</yellow> |
| ----- | -------------------- | --------------------- | --------------------- |
| $c_1$<br>(1<sup>st</sup> <yellow>dx</yellow> in MF<dark-green>Variant</dark-green><yellow>dxdxdx</yellow>) | Buy if $c_1$ cost $< \frac{1}{10}$ min$\left( c_2,a_2,\delta \right)$ | Buy if $c_1$ cost $\times (8 + $ lvl mod $7) <$ min$\left( 2 c_2,a_2,3 \delta \right)$ | Buy if $c_1$ cost $< \frac{1}{10}$ min$\left( c_2,a_2,\delta \right)$ |
| $c_2$ | | | CHECK |
| $a_1$<br>(2<sup>nd</sup> <yellow>dx</yellow> in MF<dark-green>Variant</dark-green><yellow>dxdxdx</yellow>) | Buy if<div style="text-align:left;">(1) $I$ $< \frac{1}{2} I_{\text{cap}}$; OR<br>(2) $a_1$ cost $< \frac{1}{10}$ min$\left( c_2,a_2,\delta \right)$ cost</div> | | Buy if<div style="text-align:left;">(1) $I \times 1.2$ $< I_{\text{cap}}$; OR<br>(2) $a_1$ cost $< \frac{1}{20}$ min$\left( c_2,a_2,\delta \right)$ cost</div> |
| $a_2$ | | | CHECK |
| $\delta$<br>(3<sup>rd</sup> <yellow>dx</yellow> in MF<dark-green>Variant</dark-green><yellow>dxdxdx</yellow>) | CHECK | Buy if<div style="text-align:left;">(1) $\delta$ cost $< \frac{2}{3} c_2$ cost; AND<br>(2) $\delta$ cost $< \frac{1}{3} a_2$ cost</div> | Buy if<div style="text-align:left;">(1) $\delta$ cost $< \frac{3}{4} c_2$ cost; AND<br>(2) $\delta$ cost $< \frac{3}{5} a_2$ cost</div> |
| $v_1$:$v_4$ | | | Buy if before a reset only |

#### Idle Strategies

MF — Autobuy $c_1$, $c_2$, $a_1$, $a_2$, and $\delta$. Buy $v_1$, $v_2$, $v_3$, $v_4$ only before a reset.

### BaP: Basel Problem

#### Strategy Summary

Caption: BaP<yellow>Mod</yellow><light-red>Burst</light-red><blue>C1</blue>, BaP;
Class: strat_split;

| INVIS | BaP<yellow>Mod</yellow><light-red>Burst</light-red><blue>C1</blue> | BaP |
| ----- | ------------------------------------------------------------------ | --- |
| $\dot{t}$ | | CHECK |
| $c_1$ | Buy if $c_1$ cost $\times ($lvl % $64)$ $< 2 \times$ min$\left(c_2:c_{10}, n\right)$ cost\* | CHECK |
| $c_2$:$c_{10}$, $n$ | | CHECK |
| | [FOOT;]\*If total cost to $c_1$ lvl 1 mod 64 $< 2 \times$ min$\left(c_2:c_{10}, n\right)$ cost, ✔️ $c_1$ (<light-red>Burst</light-red>) |

BaP<green>PT</green> — Altering publication points by following a publication table to reduce overall completion time of the theory to e600 $\tau$

#### Milestone Swap (<orange>MS</orange>)

The basis of milestone swap in BaP takes a combination of FI and T2. The mechanism used in unlocking milestone levels mimics the mechanism of FI, while the underlying reasons and mechanisms in swapping milestones are similar to that of T2. The summary of milestone description are as below,

Class: strat_left;

|                          |                         |                                              |
| ------------------------ | ----------------------- | -------------------------------------------- |
| 3<sup>rd</sup> Milestone | Improves $a$ formula.   | Increases $\rho$ <u>instantaneously</u>.     |
| 4<sup>th</sup> Milestone | Unlocks new $q$ layers. | Increases $\rho$ <u>gradually over time</u>. |

With the first milestone affecting $\rho$ instantaneously and the last two milestones affecting $\rho$ gradually over time, one would like to maximize the benefits from both sides by swapping between milestones by swapping milestones. By striking a balance between the time used in the two phases, one can benefit maximally from the advantages on both sides. Milestone swapping terminates at e250$\rho$ when all milestone points are allocated in all available milestone slots.

###### For more information about the BaP milestone swapping strategy, check [here.](/guides/custom-theories/#milestone-swapping-strategy)
