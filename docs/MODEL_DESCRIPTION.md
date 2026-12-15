# How FieldBirdSim models a population

FieldBirdSim 0.2.3 simulates how birds use agricultural fields and how their
numbers change over a season. A useful question is how adding flower strips
changes the number of fledglings across a landscape. Flower strips increase the food and cover
indices on selected fields. These changes can affect where adults settle
and the probability that pairs start nests. A higher count on one field alone cannot
distinguish redistribution from population growth.

The [hands-on guide](HANDS_ON_GUIDE.md#6-run-a-controlled-experiment) shows
how to run that comparison. The [model assumptions](MODEL_ASSUMPTIONS.md)
explain which inputs need calibration before drawing conclusions about a
real population.

## What the simulator tracks

The spatial unit is a field. Each field has an area, coordinates, a crop for
each year and a schedule of operations. The two species use the same landscape
but run separately. Neither species competes with the other in this version.

The simulator stores counts by field and day. It keeps adult males and females
separate, tracks nests by age and exposure, and groups juveniles by age until
they enter a free juvenile pool. It does not retain individual identities,
pair bonds or lifetime breeding histories. For example, the number of females
staying with nests is estimated from the smaller of the female count and the
active nest count on each field.

On the first arrival day, the starter run splits 100 adults per species into
50 males and 50 females. Each group is distributed by a separate multinomial
draw with equal probability for every field. Field area and crop quality do
not determine this initial draw. They can influence subsequent transitions.

## From one day to the next

Each simulation year has 365 daily rows. The active loop reads the state on
day *t* and writes the result to day *t + 1*. It starts on the arrival day
and runs through the earlier of the departure day and day 364. For example,
the first Skylark movement on day 90 appears in the day 91 counts. The
annual transition uses the departure-day row itself.

```mermaid
flowchart TD
    A[Adults at arrival] --> B[Score each field for the current day]
    H[Crops, operations and habitat measures] --> B
    B --> C[Move males and available females]
    C --> D[Draw new nests within the breeding window]
    D --> E[Age nests, draw failures and count fledglings]
    E --> F[Draw survival and advance juvenile cohorts]
    F --> G[Record the next daily state]
    G -->|Next active day| B
    G -->|Season complete| I[Read counts at departure]
    I --> J[Apply winter survival and redistribute recruits and adults]
    J -->|Next year with feedback| A
```

### 1. Habitat and field choice

The model combines seasonal food and cover indices with species-specific
crop weights. A compact expression for the utility of field *i* is

$$
U_i = w_F(F_i+\Delta F_i) + w_C(C_i+\Delta C_i) + b_i
      + m_i(P_i+W_i) + H_i - L_i .
$$

Here *b* is the crop-specific disturbance baseline. The signed terms *P* and
*W* describe short disturbances and operation windows. The multiplier *m*
modifies their combined effect. Habitat measures can change food and cover,
and hedges can add a direct attraction or avoidance term *H*. The optional
penalty *L* reduces utility when adult-equivalent load exceeds capacity.
This is a soft penalty. A separate limit on breeding territories constrains
nest starts.

For a bird moving from field *i*, the candidate set contains all fields
within its movement radius, including the current field. The model computes
Euclidean distance *d* in units of 100 m and samples destination counts
from a multinomial distribution with probabilities

$$
p_{ij} = \frac{\exp[\beta(U_j-c d_{ij})]}
{\sum_{k\in \mathcal C_i}\exp[\beta(U_k-c d_{ik})]} .
$$

A larger beta concentrates movement on high-scoring destinations. During
the breeding window, the distance cost *c* is divided by
`breeding_move_multiplier`. Both starter values are below one, so travel
becomes more costly. All males and females without active nests participate.
Females associated with active nests stay. Juveniles do not enter this daily
movement draw, even after they enter the free pool.

### 2. Nest starts

Only days inside the inclusive breeding window allow new nests. In each
field the simulator counts available females after accounting for active
nests and the waiting period after failure. The number of trials is the
smallest of available pairs, remaining brood capacity and vacant
territories. Brood capacity is estimated at field level.

With load *N* equal to adults plus weighted juveniles before movement,
the enabled density factor and initial start probability are

$$
D=\max(0.1,1/(1+\alpha N)),\qquad
p_0=\min(0.35,1/(1+\exp(-fU))) .
$$

Here *f* is `fec_scale`. The simulator scales the initial probability by
density, then by the crop and clutch timing multiplier, then by the weather
reproduction factor. It caps the probability at 0.9 after each adjustment.
Thus 0.35 limits the initial value only. A binomial draw gives the number
of new nests. A second draw assigns eligible nests to refuge habitat.

### 3. Nest survival and fledging

Open and refuge nests advance through separate age cohorts. For open nests
the daily survival probability before Skylark plot effects is

$$
s=\operatorname{clip}\left(s_0\exp[-a\max(0,-(P+0.5W))],0.0001,0.999\right).
$$

The coefficient 0.5 is the default window weight, *a* is disturbance
sensitivity and *s*₀ is baseline daily nest survival. Refuge nests receive
partial protection from pulses and a survival bonus. Eligible Skylark plots
can further modify survival and fledgling yield.

Each new nest contributes clutch size times `fledge_rate` to potential
yield. The model draws failures by field, nest age and exposure and reduces
each cohort's yield in proportion to its surviving nests. At the end of
the cycle it combines both exposure groups, applies plot and density
multipliers and rounds the nonnegative result down to whole fledglings per
field. A fledgling counts toward annual production even if it dies later.

### 4. Adult and juvenile survival

The bundled species tables use `survival_mode=annual`. For a breeding
window of *B* days, the loader converts the three inputs into daily
probabilities as follows.

$$
p_b=S_b^{1/B},\qquad p_n=S_n^{1/(365-B)},\qquad p_j=S_j^{1/365}.
$$

The two adult inputs apply to separate periods. For example, the Skylark
breeding window spans 96 days, so the two daily rates use exponents of
1/96 and 1/269 even though both input values equal 0.8124. The active loop
covers only part of the year for this species, and the annual transition
applies a separate winter draw. Reading 0.8124 as the probability of
surviving from one arrival to the next would therefore be incorrect.

The calendar determines which adult probability applies to both sexes.
The model multiplies adult and juvenile probabilities by their respective
weather factors, clips them to the interval from zero to one and draws
survivors from binomial distributions. Existing juvenile cohorts age after
the survival draw. The oldest survivors join the free pool and new
fledglings enter age zero. They first face juvenile survival on the next step.

## Management and weather

The [configuration guide](CONFIGURATION.md) describes the scenario switches.
The baseline always runs. Each intervention changes inputs to the daily model.

| Scenario | Change | What to inspect |
|---|---|---|
| A | Shift management timing | Overlap between operations and active nests |
| B | Add flower strips | Food, cover, field use and nest starts |
| C | Convert selected area to fallow | Crop-specific food, cover and disturbance |
| D | Add Skylark plots | Refuge area and species-specific effects on nest survival and yield |

**Flower strips and nest refuges enter the model separately.** For a field
whose perimeter equals the landscape median, setting the flower-strip share
from zero to 0.50 adds 0.15 to the food index and 0.125 to the cover index
before species weighting. The habitat calculation caps the share at 0.50.
This change alone leaves the refuge area unchanged.

The simulator calculates refuge area as the number of Skylark plots times
the area per plot. Refuge share affects the disturbance multiplier and,
on eligible crops, the probability of assigning new nests to refuge habitat.
The species eligibility flag controls the additional survival and yield
multipliers only. Grey Partridge can therefore still respond to changes in
refuge area.

Mowing produces a pulse on the operation day. Harvest affects the two days
on either side as well as harvest day. Insecticide stress declines with a
three-day half-life through day ten after application. Sowing, harvest and
other operation windows can overlap these pulses.

Weather is off in the starter project. When enabled, the weather module
reads dated inputs and computes daily factors for nest starts, adult survival
and juvenile survival. A factor of one leaves the corresponding probability
unchanged. Check the weather inputs and event settings before attributing
differences between runs to management.

## From departure to the next arrival

With annual feedback enabled, the model takes adults and both juvenile pools
from the departure row. A binomial draw selects juveniles that mature before
winter. They join the adults for the adult winter survival draw. The remaining
juveniles face juvenile winter survival and join the adult population in spring.
The model splits survivors into balanced male and female counts and redistributes
each sex using winter movement settings. Winter utility averages food and
cover scores for autumn and the following spring.

The next arrival count therefore depends on survival as well as reproduction.
With feedback disabled, each year starts with a fresh initial allocation.

## How the starter species differ

These values come from the bundled [Skylark](../src/fieldbird_sim/data/species/species_Feldlerche.csv)
and [Grey Partridge](../src/fieldbird_sim/data/species/species_Rebhuhn.csv)
tables. They describe the demonstration setup.

| Parameter | Skylark (`Feldlerche`) | Grey Partridge (`Rebhuhn`) |
|---|---:|---:|
| Arrival and departure, day of year | 90–300 | 1–365 |
| Breeding window, day of year | 105–200 | 110–205 |
| Daily movement radius | 300 m | 280 m |
| Breeding movement multiplier | 0.40 | 0.35 |
| Clutch size | Fixed at 3.4 | Triangular, minimum 8, mode 15, maximum 24 |
| Maximum broods per female | 3 | 2, replacement requires a loss by day 155 |
| Nest cycle | 25 days | 25 days |
| Age at release to free pool | 21 days | 15 days |
| Direct hedge preference coefficient | −0.20 | +0.10 |
| Eligible for plot-specific survival and yield multipliers | Yes | No |

The hedge coefficient describes one term in field utility. Food and cover
bonuses can also contribute. The sign of this coefficient alone cannot
predict the population response.

## Reading the results

Use the daily field counts to examine redistribution. Use
`analysis/kpi_yearly.csv` to compare annual production and adult abundance
across the whole landscape. For positive prior abundance, `lambda_prev`
is the current adult arrival count divided by the previous one. The
[starter reference values](HANDS_ON_GUIDE.md#check-the-starter-results)
illustrate why fledgling production and population change can differ.

For implementation details, see the [daily loop](../src/fieldbird_sim/legacy/simulate.py),
[habitat functions](../src/fieldbird_sim/legacy/habitat.py),
[parameter loader](../src/fieldbird_sim/legacy/species.py),
[annual transition](../src/fieldbird_sim/legacy/globals.py) and
[yearly indicators](../src/fieldbird_sim/legacy/kpis.py).
