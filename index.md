---
layout: homepage
---

I'm a high school student in Columbia, Missouri (class of 2027) who builds machine learning tools for health, agriculture, and public safety. Most of my projects start with a problem someone else is already trying to solve, such as a police department's workload, a poultry farm's heat stress, or a food bank's website.

## Research

**Multi-label ingredient classification** · Sam Houston State University, Dept. of Public Health (Dr. Kiran Sapkota's lab)
Lead researcher. Built a new image dataset and a deep learning model that identifies multiple ingredients in a food image. First author.
Behura, A., et al. "Integrating Computer Vision and Deep Learning in Nutrition: A Novel Model for Multi-Label Ingredient Classification." *Oxford Journal of Student Scholarship*, vol. 12, no. 7, Oct. 2026. [[journal](https://www.oxfordjss.org/oct-2026-vol-12-issue-7/integrating-computer-vision-and-deep-learning-in-nutrition-a-novel-model-for-multi-label-ingredient-classification)] [[preprint](https://doi.org/10.20944/preprints202604.1480.v1)]

**Mammary gland location and litter size in mammals** · University of Missouri, Bioinformatics lab (supervised by Dr. Susanta Behura, my father)
Applied computational methods to test whether co-occurring amino acid substitutions link mammary gland location and litter-bearing capacity. First author; poster at the 34th ISMB conference.
Behura, A., et al. "Co-occurring Amino Acid Substitutions Reveal Shared Evolutionary Links between Mammary Gland Location and Litter Size in Mammals." Accepted, *Journal of Evolutionary Biology* (forthcoming). [[bioRxiv preprint](https://www.biorxiv.org/content/10.64898/2026.01.25.701627v1)]

**AI-based ocular thermography for poultry** · Independent project
Designed a computer vision and thermal-imaging system for automated, non-contact heat-stress and welfare monitoring, built for multi-bird monitoring and mobile deployment. U.S. Patent Application No. 64/232,871. Sole author.
Behura, A. "An AI-enabled radiometric ocular thermography framework for monitoring heat vulnerability and welfare in poultry." Under review, *Engineering Applications of Artificial Intelligence*. [[preprint](https://doi.org/10.21203/rs.3.rs-11013455/v1)]

**Cell segmentation and tracking** · University of Missouri, Dept. of EECS (Dr. Filiz Bunyak's lab)
Developed and evaluated a segmentation and tracking pipeline for time-lapse cell video on the Cell Tracking Challenge benchmark. [[results (MU-6)](https://celltrackingchallenge.net/participants/MU-US/)] In the same lab, analyzed hundreds of facial images for heat stress–associated emotional patterns.

## Projects

**AI tools for the Columbia Police Department** · grades 11–12
Worked with the mayor and assistant police chief to identify technology gaps, then built three AI tools for department health and efficiency. Presented them to leaders of 8 departments in 7 states, including the U.S. Capitol Police and NYPD, and published guidance for law enforcement in *Police1*.

## Leadership and service

**AI Club (founder and co-president).** Started Rock Bridge's first AI club: about 20 members, bi-weekly sessions, and hands-on projects, including a tool for diabetic patients that won the AI Equity Project's Overall Impact & Commitment to Bettering AI Award. Built with Dr. Niraj Arora, Dr. Idethia Harvey, and Dr. Muhammad Waqar Salam.

**Speech and Debate (chairman).** Public Forum Debate Chair; taught 45+ students and led evidence collection for about 13 tournaments.

**Food Bank for Central & Northeast Missouri.** Updated the website to make resources easier to find and built a recipe tool based on dietary needs and resource access (featured by KRCG-TV). President of Feeding CoMo, a volunteering club of about 20.

**Schoolhouse.world tutoring.** Top 5% tutor; 150+ SAT, math, and CS sessions for 123 learners in 17 countries. As Dialogues club president, facilitated 25 conversations on societal issues.

**Science Olympiad (chairman).** Competed on the A-team all four years and helped write 250+ pages of study guides.

**Also:** Model United Nations president; Missouri Boys State (elected Circuit Court clerk, later appointed Supreme Court clerk); Waffle Club co-founder (now Breakfast Club).

## Writing

Commentary on AI adoption in public education, *Columbia Missourian*. An essay on the ethics of brain-computer interfaces, *Medium*.

## Awards and honors

- Presidential AI Challenge national finalist (top 5 of 2,500+); $7,500 award; invited to a White House reception
- Speech and Debate: 2026 Missouri State Champion in U.S. Extemporaneous Speaking; top 30 of 190 at 2025 NCFL Grand Nationals; top 63 of 983 in Extemporaneous Debate at 2026 NSDA Nationals; NSDA Academic All American
- National Merit Scholarship Semifinalist
- Missouri Seal of Biliteracy and Global Seal of Biliteracy (French)
- Missouri Scholars Academy
- Science Olympiad state results: 1st in Experimental Design (2023); 4th in Disease Detectives and Detector Building (2024); 2nd in Disease Detectives (2026)
- HOSA: 2nd in Health Education (2024 state); 2nd in Biomedical Debate (2026 state); two-time International Leadership Conference qualifier

{% assign photos = site.data.gallery %}
{% if photos and photos.size > 0 %}
## Gallery

<div class="gallery">
{% for p in photos %}
<figure><img src="{{ p.file | relative_url }}" alt="{{ p.alt }}" loading="lazy"><figcaption>{{ p.caption }}</figcaption></figure>
{% endfor %}
</div>
{% endif %}
