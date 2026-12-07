# Md. Shakhawat Hossen

Cybersecurity researcher and PhD student in Cybersecurity at Old Dominion University (Norfolk, Virginia). M.S. in Cybersecurity, Fordham University. Before graduate school I spent more than ten years in IT infrastructure and security engineering, most recently as a Cybersecurity Engineer in a banking security operations centre.

## Research focus

My current work is on adaptive, human-in-the-loop detection of AI-cloned voices for bank and credit-union contact centers: wrapping a frozen voice detector in a small policy layer (calibration, smoothing, a warning threshold and a consecutive-hits rule) that can be adjusted from agent feedback without retraining the model. It builds on my Fordham capstone project, EchoShield.

Other interests: security of large language models, cyber-physical and IoT/OT security, and applied cryptography.

## Open-source research code

These repositories are early-stage research code. They have been tested only on synthetic data and are not connected to any real detector, telephony system or deployment.

| Repository | What it does |
| --- | --- |
| [echoshield-adaptive-policy](https://github.com/hossenmdshakhawat/echoshield-adaptive-policy) | Policy engine (calibration, smoothing, threshold, consecutive hits) and a feedback adapter that updates the policy from labelled calls |
| [telephony-channel-simulator](https://github.com/hossenmdshakhawat/telephony-channel-simulator) | Telephone-channel degradations for test audio: 8 kHz band-limit, G.711 mu-law/A-law, noise and packet loss |
| [voice-detection-eval-toolkit](https://github.com/hossenmdshakhawat/voice-detection-eval-toolkit) | Per-condition detection metrics with confidence intervals, and paired comparison of two warning policies |
| [contact-center-voice-warning-prototype](https://github.com/hossenmdshakhawat/contact-center-voice-warning-prototype) | Warn-only agent console that replays detector scores, with a post-call feedback log and false-alert report |
| [voice-warning-deployment-guide](https://github.com/hossenmdshakhawat/voice-warning-deployment-guide) | Working-draft guide for teams evaluating a cloned-voice warning, with a threshold planner and a score drift monitor |

## Background

- PhD student, Cybersecurity, Old Dominion University
- M.S. in Cybersecurity, Fordham University
- B.Sc. in Electrical and Electronic Engineering, American International University-Bangladesh
- Certified Ethical Hacker (CEH), Certified SOC Analyst (CSA), CCNP Collaboration

## Contact

[Portfolio website](https://hossenmdshakhawat.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=FNIfCAcAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/md-shakhawat-hossen-57692060)
