` From:  "R. Scott Kemp"`

` Subject: COVID Research digest #8, April 10`

` Date:  April 10, 2020 at 5:40:38 PM EDT`

In this digest, important findings on how close we might be to herd
immunity and the duration of immunity once obtained. Also, a
chloroquine update.

-Scott


## INDIVIDUAL IMMUNITY
[This is a study of 175 PCR_confirmed COVID patients](https://www.medrxiv.org/content/10.1101/2020.03.30.20047365v1.full.pdf) all
with *mild* symptoms. 165/175 (94%) seroconverted for S-protein
sensitive antibodies. No data on whether the 6% with S-protein Ab
might have a N-protein antibodies.  The distribution of viral titers
is given.

[This study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2851497/) looked at the
long-term immunity for SARS-CoV-1 patients. 94% were still IgG immune
after 2 years, and 56% were immune at 3 years.

## HERD IMMUNITY
The town of Gangelt in Germany is the first to publish serologic
antibody 
[test results](https://www.land.nrw/sites/default/files/asset/document/zwischenergebnis_covid19_case_study_gangelt_0.pdf) on
a large, randomized subset of the population. Sampling about 1000
people (age distribution unreported), they found 15% were or were
previously infected based on PCR and detectable antibodies, yielding
an infection-fatality-rate of 0.15%. Details about the testing
criteria are not yet published. Using this preliminary rate, we can
estimate the number of serologically-positive cases for the United
States from the fatality rate. Using the 
[IHME curve-fitting models](https://covid19.healthdata.org/united-states-of-america), that data
predicts 35 million immune persons around May 1 (95%CI: 20M–69M),
which is when the first wave of fatalities is expected to end. This
implies the disease is only slightly (~1.5x) more deadly than
influenza but spreads a lot faster. Adjustments for age and incidence
of comorbidities are needed to refine this estimate.

## EPIDEMIOLOGY
[A paper suggesting a 4-day work-week followed by a 10-day lock-down](https://www.medrxiv.org/content/10.1101/2020.04.04.20053579v1.full.pdf) (instead
of a weeks-long cycles) to allow business to operate with predictability.

Here is a study exploring whether massive,
[randomized testing of asymptomatic people](https://www.medrxiv.org/content/10.1101/2020.04.01.20049981v1.full.pdf)
can be combined with social isolation to keep R<1 under a steady-state
operating conditions.

[This study using contact-tracing data](https://www.medrxiv.org/content/10.1101/2020.04.04.20053058v1.full.pdf) analyzed
318 identifiable outbreaks and found most were correlated with family
gatherings, then public transportation at about half the intensity.
Very few cases associated with restaurants, entertainment, or shopping.

Here is a neat
[Markov-chain based model](https://www.medrxiv.org/content/10.1101/2020.04.06.20054320v1.full.pdf) estimating
reproductive R based on a confinement factor and
household-permeability factor.

[This study](https://www.medrxiv.org/content/10.1101/2020.04.02.20051417v1.full.pdf) of
346 viral genomes predicts that SARS-CoV-2 was spreading in the state
of Washington for ~44 days before it was first detected.


## PROPHYLAXIS
A study on how to
[optimally allocate face masks](https://www.medrxiv.org/content/10.1101/2020.04.04.20052696v1.full.pdf)
between elderly, infectious, and other cohorts, as a function of resource shortage.

A meta-analysis on the
[efficacy of mask usage](https://www.medrxiv.org/content/10.1101/2020.04.03.20051649v1.full.pdf) by
both healthcare workers and the general public.


## DIAGNOSTICS
[A study of 533 patients found that self-collected PCR samples](https://www.medrxiv.org/content/10.1101/2020.04.01.20050005v1.full.pdf)
were virtually as effective as professionally collected samples. Also gives
sensitivity of different sampling locations, including those like
tongue swab. Study intelligently uses PCR cycle threshold to determine
viral loadings in each sample.

The PCR standard for detecting active infections is being recognized
as having high false-negative rates. 
[This study](https://www.medrxiv.org/content/10.1101/2020.03.28.20045765v1.full.pdf)
out of China found that one instance of a PCR test was only able to
diagnose about 66% of moderate infections currently hospitalized.
Those infections were later confirmed by IgG. As noted in my prior
digest, the Chinese PCR test is known to be noisy and might have lower
sensitivity than the US test.
A [similar discordance](https://pubs.rsna.org/doi/10.1148/radiol.2020200642) was found with
chest CT scans.

A [reanalysis of PCR time-series](https://www.medrxiv.org/content/10.1101/2020.04.05.20053355v1.full.pdf)
out of the UK aimed to find the time-dependent probability of a false
negative if there was at least one other positive PCR test in the
patient’s history.


## THERAPIES

### Dose vs. Treatment Onset
[This study](https://www.medrxiv.org/content/10.1101/2020.04.04.20047886v1.full.pdf) a
simple model to estimate the relationship between drug effective
concentration (ECxx) values for antivirals to the time of treatment
onset. It’s a bit simplistic but didactic.

### Ivermectin
I am reporting this because of the neat mechanism of antiviral action.
It was previously found that the FDA-approved anti-parasitic drug
[Ivermectin impedes transport](https://10.0.4.104/AAC.49.7.2589-2597.2005) of viral proteins into a
cell’s nucleus, which a mechanism by which viruses can degrade human
immune response to promote its survival. Ivermectin shown to have some
[effect on Zika](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5977248/#B91-viruses-10-00255). A
[new study on Ivermectin](https://doi.org/10.1016/j.antiviral.2020.104787) show the drug is
effective against SARS-CoV-2 at therapeutic levels *in vitro*.

### The Chloroquine Battle Continues. Is Azithromycin the real answer?
The French group Gautret et al, has updated their
[earlier study](https://doi.org/10.1101/2020.03.16.20037135) with a 
[new paper](https://www.mediterranee-infection.com/wp-content/uploads/2020/03/COVID-IHU-2-1.pdf)
showing efficacy of hydroxychloroquine+azithromycin combination therapy. The
new paper has n=80 cases and all cases continue to show good rates of
viral clearance based on viral cultures (a gold-standard test that
measures active virus) compared to average clearance published in
other studies, as Gautret’s work has no internal control cohort.
 Patients were started on the combination therapy while they were
still relatively healthy.

Several groups have performed statistical reanalysis of Gautret’s
[original paper using hazard ratios](https://www.medrxiv.org/content/10.1101/2020.03.22.20040949v1) and
[Bayesian statistics](https://www.medrxiv.org/content/10.1101/2020.03.31.20048777v1.full.pdf).
These papers found virtually no effect for hydroxychloroquine (HCQ)
alone, but some evidence that combination therapy might work.  Given
that China was using antibiotics heavily in their early treatment
regimens, this might explain initial Chinese enthusiasm chloroquine.
Azithromycin (AZ) on its own has been found to be useful in chronic
obstructive pulmonary disease. Data from
[this study suggest the reason](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4923851/) is primarily
AZ’s ability to increase expression of interferons by the immune
system, which also have antiviral effects. Another study found that AZ
[by itself inhibits fibroblasts](https://respiratory-research.biomedcentral.com/articles/10.1186/s12931-020-1275-8),
which are responsible for scarring of lung tissue. AZ also inhibits
viral replication directly, but not at therapeutic doses. Many (about 19)
US-based [clinical trials](https://clinicaltrials.gov/ct2/results?cond=COVID&term=azithromycin&cntry=&state=&city=&dist=)
are aiming to tease apart the Azithromycin effect.

Another French group led by Molina published a
[wide-publicized study that found no effect](https://doi.org/10.1016/j.medmal.2020.03.006) of
the HCQ+AZ combination treatment in a smaller study of n=11, also
without internal controls. There are important caveats, however.
Molina used qualitative PCR to determine the presence of viral RNA
(not as accurate as viral cultures) and may thus be detecting inactive
virus. Also, their patient cohort was much less healthy: 8/11 had
comorbidities, 10/11 had already progressed to the point of being
febrile and needing oxygen before the initiation of treatment. It
would have been optimistic for such late-stage treatment to have
produced a useful outcome. Usefully, their study showed that 600mg/d
HCQ produced ~EC70 therapeutic levels within 3 days.