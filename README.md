# Does brain connectivity follow depression?

**Atrim Das** · Independent study · [Transdiagnostic Connectome Project](https://doi.org/10.18112/openneuro.ds005237.v1.1.3) · [NIMH Ketamine Mechanism of Action Study](https://doi.org/10.18112/openneuro.ds005917.v1.2.0)

I could pick out the same person from two blocks of resting brain scans **86% of the time at one site and 72% at the other**. Yet when I tried to estimate how depressed someone was at a different site, adding their connectivity pattern to age, sex and head motion saved almost nothing in prediction error.

What if I compared each person with themselves? In 22 patients scanned after both ketamine and placebo, the median difference in symptom severity was six points. I found little evidence that my connectivity score followed those differences. The most promising anatomical result also became harder to interpret once I checked how I had drawn the boundaries between brain regions.

[Study design](#study-design) · [Results](#what-i-found) · [MRI methods](#from-scans-to-brain-networks) · [FreeSurfer](#what-i-learnt-from-one-freesurfer-reconstruction) · [Limitations](#limitations) · [Data and analysis record](#data-and-analysis-record)

## Why I asked

In an earlier hospital study, I measured serum hydrogen sulphide in people with major depression and healthy controls. The two groups differed substantially. Among the patients, though, knowing someone's hydrogen sulphide level told me little about how severe their symptoms were.

That experience shaped the question I asked of brain scans. A person's pattern of connections might be distinctive enough to recognise them even if it barely changes as their symptoms improve. I wanted to find out what I could learn about someone from one scan, what I could learn from a second visit and how much of their functional connectivity I could explain from the white matter pathways I reconstructed.

## Study design

I worked with two public datasets. I used the first to build and test a model, then fixed the model before I examined the paired clinical scores in the second. I measured symptom severity with the Montgomery–Åsberg Depression Rating Scale (MADRS). Higher scores indicate more severe symptoms.

| Question | Sample | How I tested it |
| --- | --- | --- |
| Could I recognise the same person twice? | 208 people at two sites, 832 resting runs | I split each session into two blocks and tried to match each person across blocks. |
| Could I estimate severity at a new site? | 117 patients from the first sample | I trained at one site and tested at the other, then reversed the sites. |
| Did the score follow symptoms? | 22 patients with major depression in the NIMH study | I compared each patient's post-ketamine and post-placebo visits. |
| Did a person's own white matter give a better fit? | 18 of the 22 patients | I compared each functional map with that patient's structural network and with each of the other 17 networks. |

![Six panels showing participant selection, reliability, prediction errors, graph thresholds, paired symptom results and structure–function matching.](figures/study-overview.png)

*The first panel follows patients through selection. For the repeatability analysis I also included 85 general-population participants. The top-right panel shows how little prediction error changed when I added connectivity. Its interval holds fitted predictions fixed. I also repeated the entire training procedure, as described in the results.*

## How I tested the clinical questions

For the **resting-state fMRI and functional connectivity analysis**, I started with the cleaned regional time series from the Transdiagnostic Connectome Project (TCP). I checked the labels and their order, then calculated the Pearson correlation between each pair of 400 cortical regions. I applied Fisher's z transformation to the correlations in each run before averaging across the four runs.

For scan matching, I kept all **79,800 unique connections**. To predict severity I had just 74 patients to train on in one direction and 43 in the other. I therefore summarised the connections as 28 averages within and between seven networks. I later repeated the analysis with all 79,800 connections to see what I had lost by averaging.

For the **statistical modelling of neuroimaging and clinical data**, I first fitted an ordinary least squares model using age, recorded sex and head motion. I then used ridge regression to ask whether connectivity could explain the errors left by that model. I estimated the covariate adjustments and scaling on the training data and chose the ridge penalty by five-fold cross-validation within the training site. I left the second site untouched until testing.

I measured any gain in the same units as the symptom scale.

**Error saved = mean absolute error with clinical covariates alone − mean absolute error after adding connectivity.**

A saving of one point would mean that, on average, adding the scan brought the estimate one MADRS point closer to the recorded score.

## What I found

### 1. I could match scans more easily than I could reproduce individual measurements

The full pattern matched the correct person in **86.4%** of cases at site 1 and **72.4%** at site 2. For the 28 network averages, the median absolute-agreement intraclass correlation, ICC(A,1), was **0.49** and **0.41**.

I checked how much information I lost by averaging. Among the 117 patients with clinical ratings, identification fell from 82.4% to 37.8% at site 1 and from 74.4% to 39.5% at site 2. Many small differences across the full pattern helped distinguish people within a session.

### 2. Connectivity added almost nothing to prediction at the other site

| Test site | Patients | Baseline error | Error with connectivity |
| --- | ---: | ---: | ---: |
| Site 1 | 74 | 9.24 | 9.24 |
| Site 2 | 43 | 7.68 | 7.68 |

*Mean absolute errors in MADRS points, rounded to two decimals.*

Across both sites, the estimated saving was **−0.001 MADRS points**. Resampling patients while keeping the two fitted models fixed gave a narrow 95% interval of −0.04 to +0.04. The baseline and imaging models gave almost identical predictions. When I repeated training, including penalty selection, in 500 bootstrap samples, the interval widened to **−1.59 to +0.22**. Some refitted models gave connectivity more weight and made larger errors.

None of the 12 additional checks gave an interval entirely above zero. I also tried all 79,800 connections. The gains were 0.001 and 0.011 points at the two sites. Averaging had cost me information about identity, but retaining that information did little for severity prediction.

#### Why the graph threshold mattered

A recurring question in **connectomics, network neuroscience and brain network analysis** is which connections to keep. I tried five rules on the same 117 patients. When I kept the strongest 20% of connections in each person, binary global efficiency correlated **−0.53** with overall connectivity strength. When I used the same correlation cut-off for everyone, it correlated **+0.86**.

With a fixed cut-off, stronger networks could retain more edges and acquire shorter paths. A fixed percentage gave each person the same number of edges. The sign reversal concerned efficiency and overall strength. In the separate symptom analysis, all 45 graph–MADRS intervals included zero.

### 3. Symptoms differed between visits while the frozen score barely moved

Seventeen of 22 patients had lower MADRS scores after ketamine. The median paired difference, ketamine minus placebo, was **−6 points**. The median absolute difference in the connectivity score was **0.11 points**.

I found no clear association between the paired differences in symptoms and the paired differences in the score. Spearman's ρ was **−0.057** (95% interval −0.518 to +0.403, permutation p = 0.782). After accounting for infusion order and head motion, it was −0.090.

I had trained the score on differences *between* people. A change *within* someone could involve a different set of connections. With 22 pairs, the interval still allowed sizeable associations in either direction.

### 4. Did each patient’s own white matter explain their functional connectivity best?

I used the same 100 cortical regions for both imaging methods. I accounted for the distance between regions and whether they lay in different hemispheres, then compared the ranks of the structural and functional connections. To estimate how often I could get as good a match by chance, I reassigned whole structural networks to patients 5,000 times.

A patient's functional pattern fitted their own structural network slightly better than it fitted other patients' individual networks. The mean correlations were **0.0730** and **0.0614**. The difference was **+0.0116** (95% interval +0.004 to +0.019, permutation p = 0.0048).

Thirteen of the 18 patients showed this advantage. When I also accounted for region size and distance, the mean advantage was +0.0131 (p = 0.002).

Then I changed the order of the calculation. I averaged the other 17 structural networks first and fitted that single average to the patient's functional map. **The average network fitted better than the patient's own**, by 0.021 in correlation units. Averaging may have reduced measurement noise.

![Sensitivity of the matching advantage to edge selection, scan halves and network diffusion settings, alongside the fit of direct and indirect models.](figures/structure-function-checks.png)

*Each point on the left shows the mean advantage of the patient's own network under one analysis choice. The right panel compares the fitted correlations as the model gives more weight to indirect routes.*

#### Could indirect routes help explain functional connectivity?

For the **computational modelling of brain structure and function**, I used a heat kernel, **H(t) = exp(−tL)**. Here L is the normalised graph Laplacian and exp denotes the matrix exponential. Increasing t lets longer routes through other regions contribute more to the model.

![Modelled spread from one region across the group-average structural network at three settings, with split-half similarity plotted on the right.](figures/network-diffusion.png)

*I started the simulation at the most strongly connected region of the average network. The coloured dots show how the model redistributes a signal. The time parameter is a mathematical setting. It has no units of seconds.*

At the prespecified setting t = 1, the model's fit exceeded that of direct links by 0.0226 in correlation units. I compared that gain with 5,000 spatial rotations of the cortical map. The difference was inconclusive (p = 0.1264).

#### Could the atlas itself explain the match?

Both imaging methods used the same regional boundaries. If a boundary fell a little too far to one side, the same neighbouring region could gain both functional signal and streamline endpoints. The two maps could then look unusually alike.

I investigated this **after seeing the matching result**. In simulations with no individual structure–function link, roughly 5 mm of shared displacement could reproduce the original advantage. That number comes from a simulation. The actual size of any registration error remains unknown.

![Simulated matching advantage increases with shared displacement of regional boundaries. A second panel compares simulated explanations with the observed result.](figures/atlas-displacement.png)

*The dashed line on the left marks the observed advantage. On the right, the black diamond marks the real data among simulated scenarios. Several explanations overlap.*

The structural and functional maps also agreed weakly about which regions appeared displaced within a person (r = 0.042, p < 0.001). After I adjusted for sensitivity to boundary shifts and restricted the comparison to connections available in everyone, the advantage was **+0.0033** (95% interval −0.0016 to +0.0082, p = 0.1812). I changed two things at once. I cannot say how much of the difference came from the spatial adjustment alone, or distinguish registration error from genuine variation in where cortical areas lie.

## From scans to brain networks

> **Private review copy.** The figures below include individual MRI scans and cortical reconstructions.

### Which scans could I use?

One part of the **processing, quality control and analysis of large-scale neuroimaging datasets** that mattered here was keeping track of who dropped out at each step. Of 149 TCP patients, 147 had all four resting runs and 142 had four full-length runs. Requiring mean framewise displacement of at most 0.20 mm in every run left 123 patients. Of those, 117 had a usable MADRS score. At the second site, the patients I excluded on scan quality grounds were older on average.

The NIMH study gave me raw images. Twenty-four patients had a resting scan at both visits. For 23 of them, both scans were complete. I used the first complete resting run at each visit, two to three days after infusion. Before opening their symptom scores, I needed to know whether I was measuring the same piece of cortex twice.

### How I mapped the cortex on each scan

I started with the T1-weighted **structural MRI**. I used N4 bias correction in **ANTs** to reduce uneven brightness, then aligned each scan to a template using affine and nonlinear SyN registration. I used Atropos to separate cerebrospinal fluid, grey matter and white matter. I then brought the atlas labels back into each person's own anatomical space with nearest-neighbour interpolation.

I recovered all 400 cortical regions in both pilot scans. That check told me every label had survived the transformation. I still had to consider whether each boundary fell in the right place, a question that came up again when I compared structure with function.

**Anatomical registration and parcellation · Raw Cell 4**  
Each half shows one pilot participant. Read down the rows from the brain outline to the tissue classes and then to the 400 regions coloured by network.

![Two T1 scans in three planes with brain outlines, tissue segmentation and cortical network labels.](figures/anatomical-parcellation.png)

### Did both visits line up with the same anatomy?

I used another patient's anatomy as a check. If a resting scan aligned just as well with someone else's white matter boundary, I would have little reason to trust the alignment. All 46 scans fitted their own anatomy better. One pair exceeded my 10 mm limit for front-to-back stretching, leaving **22 patients** for the symptom analysis.

I also required the two visits to align within 2 mm, at least five minutes of usable data per visit and at least 30 residual degrees of freedom after cleaning. I checked that at least 85% of regions retained signal in each of six networks. The limbic network was exempt from this last rule.

**Resting-state fMRI quality control · Raw Cell 7**  
The top middle panel shows the pair that exceeded the stretching limit. The bottom right shows how many pairs remained after each check.

![Six quality checks for 23 pairs of resting scans, covering registration, distortion, visit alignment, movement, signal coverage and exclusions.](figures/resting-qc.png)

**Visual check of all 46 scans · Raw Cell 7**  
I placed each patient's T1 white matter boundary in orange over both resting scans. Looking across each pair let me inspect where the outline followed the tissue boundary and where it drifted.

![Paired ketamine and placebo scans for 23 patients with the anatomical white matter outline in orange.](figures/visit-alignment.png)

### Which way did the diffusion gradients point?

For the **diffusion-weighted MRI (DWI), tractography and structural connectivity analysis**, I first checked a detail that the colour maps alone could hide. Reflecting the left–right component of a diffusion direction can leave the colour unchanged. The reconstructed path can still turn the wrong way.

I fitted diffusion tensors with **DIPY** and checked 24 combinations of axis order and sign in two pilot scans. The stored directions followed the visible tract and gave a mean trial streamline length of **42.5 mm** in both scans. Applying the usual **FSL** convention to these files would have mirrored the left–right component. The means then fell to **18.9 mm and 16.5 mm**. I checked left and right against the T1 images before keeping the stored directions.

**Diffusion gradient orientation · Raw Cell 3**  
Compare the short yellow lines in panels B and C. They cut across the tract in B and follow its curve in C. Panel D shows where the two choices fall among all 24 configurations.

![Colour map, mirrored and stored principal diffusion directions, and mean trial streamline lengths in two pilot scans.](figures/gradient-orientation.png)

### How I corrected movement and distortion

A head turn changes the direction of a diffusion gradient relative to the brain. I estimated rigid head motion and rotated the gradient vectors accordingly. I also modelled front-to-back stretching from eddy currents. I first aligned volumes to averages at the same diffusion weighting, then refined the fit against images predicted from a diffusion tensor model.

In the two pilot scans, gradient direction explained **83.46% and 80.21%** of the estimated stretching variation. I checked the corrected scans against each person's T1 white matter boundary. The dataset lacked a reverse phase-encoded reference, so some susceptibility distortion could remain.

**Diffusion MRI correction · Raw Cell 11**  
The middle images show how much scans acquired with opposite diffusion gradients differed before and after correction. The final column shows the T1 white matter boundary on the diffusion scan.

![Motion and gradient-dependent stretching across volumes, before and after difference images and anatomical alignment for two scans.](figures/diffusion-correction.png)

### How I built each structural connectome

Nineteen of the 23 patients with two complete resting visits also had complete diffusion data. Eighteen entered the structure–function comparison. I used **MRtrix3** to generate 100,000 deterministic streamlines per participant. At each 1 mm step, the algorithm followed the main direction of the local diffusion tensor. I set a fractional anisotropy threshold of 0.10, a maximum turn of 45° and a length range of 20–250 mm.

I assigned each endpoint to a cortical region within 4 mm. With 100 regions, the symmetric matrix contained **4,950 possible region pairs**. I weighted each pair by ln(1 + C), where C is its streamline count, and extracted the functional signals again at the same 100-region resolution.

**From diffusion directions to structural connectivity · Raw Cell 12**  
Each row shows one pilot scan. The first two panels show the main diffusion direction and the cortical regions. The next two show a sample of the reconstructed streamlines. Each square in the last panel represents a pair of regions, with colour showing the streamline count on a logarithmic scale.

![Two diffusion direction maps, 100-region parcellations, axial and coronal streamline views and 100 by 100 connectivity matrices.](figures/tractography.png)

How much did the network depend on those choices? Increasing the number of streamlines to 250,000 barely changed the ranking of connections (r = 0.99). Reducing the endpoint search radius to 2 mm changed it more (r = 0.89). Reconstructing the network from separate halves of a scan gave lower agreement still (r = 0.69).

## What I learnt from one FreeSurfer reconstruction

I explored **structural MRI and cortical reconstruction, including FreeSurfer**, in a separate pilot with one T1 scan. Several folds near the outside of the brain looked unusually thin. They were also unusually bright. I wanted to see where FreeSurfer had placed the boundary between grey and white matter.

I used SynthSeg tissue labels to guide intensity correction, revised the white matter mask and resumed reconstruction in **FreeSurfer 7.4.1**. I compared surface area, thickness and volume with my own calculations and inspected the surfaces on the T1 scan. Mean thickness across 34 corresponding regions correlated at r = 0.94 between hemispheres.

**Cortical surfaces and thickness · FreeSurfer Cell 3**  
The blue line traces the white matter surface and the orange line traces the pial surface. Below the slices, the two cortical views show estimated thickness in millimetres. Each point in the plot compares one region across hemispheres.

![Three anatomical views with white and pial surfaces, two cortical thickness maps and a left–right comparison of 34 regions.](figures/freesurfer-surfaces.png)

I then went back to the bright folds. The proportion of surface area with estimated thickness below 1 mm fell most sharply in those regions.

| Surface area with thickness below 1 mm | Standard reconstruction | Revised reconstruction |
| --- | ---: | ---: |
| Left hemisphere | 1.30% | 0.47% |
| Right hemisphere | 1.74% | 0.73% |
| Bright folds on the left | 8.03% | 0.15% |
| Bright folds on the right | 7.87% | 0.31% |

**A closer look at the bright folds · FreeSurfer Cell 3**  
The close-ups show where the surface boundaries fall. The dashed line on each thickness distribution marks 1 mm, the cut-off I used for the table.

![Enlarged views of bright cortical folds in each hemisphere beside whole-cortex thickness distributions.](figures/freesurfer-folds.png)

The change told me how sensitive the estimate was to image brightness and tissue classification. I had no independent anatomical reference to establish which boundary was more accurate. **I kept this pilot separate from all four study results.**

## Limitations

- **Time and sample size.** The repeatability scans came from one session. The NIMH comparison had two post-infusion observations per patient. I could assess paired differences, but I could neither establish long-term stability nor predict treatment response from a pretreatment scan.
- **Clinical differences across sites.** The TCP patients had mixed diagnoses. Median MADRS was 5 at one site and 12 at the other. The release also prevented me from checking how close the ratings were to the scans.
- **Generalisability.** I tested the anatomical match in 18 people. I have yet to repeat the comparison in an independent sample.
- **Anatomical uncertainty.** My tensor model followed one direction per voxel and could miss crossing fibres. The diffusion scans lacked a reverse phase-encoded reference, leaving some distortion unresolved. Streamline counts depend on reconstruction and endpoint assignment.

**What I would check next.** I would repeat the atlas analysis on exactly the same connections, hold the size and distance adjustments fixed and add only the displacement terms. I would estimate the change with paired resampling. With repeated diffusion and resting scans, I could then ask which features stay characteristic of a person and which follow their symptoms over time.

### What could I have missed?

I simulated studies of the same size with effects I specified in advance. Each percentage below is the share of simulations in which the test detected that effect. I simulated the two clinical questions separately.

| Assumed share of variance | Connectivity explaining severity across sites | Symptoms explaining change in the connectivity score |
| --- | ---: | ---: |
| 10% | 9% | 29% |
| 20% | 14% | 52% |
| 35% | 27% | 76% |

For the 18-person anatomical comparison, I simulated an advantage in correlation units. The test detected an advantage of 0.005 in 14% of runs, 0.010 in 55% and 0.020 in 99%. These percentages depend on how I generated the simulated data. They help explain why I would hesitate to rule out a modest association.

## Data and analysis record

- [Transdiagnostic Connectome Project, OpenNeuro ds005237 v1.1.3](https://doi.org/10.18112/openneuro.ds005237.v1.1.3) · [Dataset paper](https://doi.org/10.1038/s41597-025-04895-z)
- [NIMH Ketamine Mechanism of Action Study, OpenNeuro ds005917 v1.2.0](https://doi.org/10.18112/openneuro.ds005917.v1.2.0)
- [Yan et al. cortical atlas](https://doi.org/10.1016/j.neuroimage.2023.120010) · [Functional connectome fingerprinting](https://doi.org/10.1038/nn.4135)
- [OSF registration for the paired symptom analysis](https://osf.io/fz6u5/) · This registration covers question 3. The later atlas analysis was exploratory.

I ran the analyses in Python on Kaggle using NumPy, SciPy, pandas and NiBabel. I used fixed random seeds, file checksums and tests with known answers.

### **FSL, FreeSurfer and other widely used neuroimaging software packages**

I used the FSL gradient convention as a reference. I implemented motion and eddy-current correction in Python, used ANTs for registration, DIPY for tensor checks and MRtrix3 for tractography. FreeSurfer was part of the separate cortical pilot.

**Code authorship**

All code was independently written and executed by the author. Claude was consulted for identifying potential coding errors and reviewing the implementation.
