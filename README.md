# Kareem Pascal

AI Specialist | OT/IT Cybersecurity Engineer

## Projects

| Project | What it is | Highlights |
|---|---|---|
| [**TripMind**](https://github.com/KareemPascal/tripmind-ai-travel-agents) | LangGraph multi-agent system that turns a travel request into a personalised day-by-day itinerary | Evaluated on the RealTravel benchmark with 5 metrics; model-size × temperature sweep; unit tests |
| [**MedVault**](https://github.com/KareemPascal/medvault-clinic-security) | Security hardening of a React + Firebase clinic app | Field-level encryption, digital signatures, SET-style payments, least-privilege Firestore rules; 100 unit tests + 29 rules tests (17 fail on the original rules) |
| [**EGP Vision**](https://github.com/KareemPascal/egp-vision-currency-detector) | YOLOv8n detector for Egyptian banknotes and coins on a dataset I built and labelled | Test mAP50 0.983 after finding and merging duplicate class labels (raw: 0.816) |
| [**FleetMind**](https://github.com/KareemPascal/warehouse-robot-planning) | Autonomous warehouse robots: occupancy-grid mapping, A*, learned navigation and multi-robot dispatch | DQN tuned with PSO reaches 97.9% route success (from 0% in the original design); priority aging stops low-priority orders starving; 0 collisions |
| [**SmartFit**](https://github.com/KareemPascal/smartfit-flutter-fitness-app) | Flutter workout planner and gym finder (MVVM, Firebase) | Consent-gated health data, owner-only Firestore rules, no secrets in the repo |
| [**PawPrint**](https://github.com/KareemPascal/pawprint-breed-classifier) | VGG16 vs DenseNet121 vs Swin-T on 37 pet breeds | Swin-T 93.5% with 73× fewer trainable parameters; McNemar tests instead of eyeballing accuracy |
| [**RecallNet**](https://github.com/KareemPascal/hopfield-rbm-cifar10) | Do Hopfield memory layers help a CNN? Six models on CIFAR-10 | Added the missing baseline and McNemar tests: the "best" memory layer (+0.8 pts) is not significant (p = 0.069) |
| [**BuySignal**](https://github.com/KareemPascal/buysignal-purchase-prediction) | Purchase-intent prediction from web sessions | Found that SMOTE-before-CV inflated Random Forest AUC (0.978 → 0.927 when fixed) |
| [**GradeLens**](https://github.com/KareemPascal/gradelens-exam-scores) | Exam score prediction that uncovered how the dataset was made | Recovered formula gives 88.7% of unseen scores exactly; showed that R² 0.73 was already close to the ceiling |
| [**StreamSignal**](https://github.com/KareemPascal/streamsignal-spotify-analysis) | Do TikTok and YouTube views go with Spotify streams? 4,598 recordings | Artist-level bootstrap; found that the original "best quarter" was a single song |
| [**BinWise**](https://github.com/KareemPascal/binwise-packing-optimizer) | Exact search vs a grouping genetic algorithm for bin packing | Proves optimal packings up to 60 items; found that the original crossover duplicated every item, so it never evolved |
| [**PulseCast**](https://github.com/KareemPascal/pulsecast-rmi-pubsub) | Topic-based publish/subscribe over Java RMI | Dead-subscriber eviction, no lock held during remote calls, end-to-end RMI test |
| [**SkyLedger**](https://github.com/KareemPascal/skyledger-airline-booking) | Event-sourced airline booking desk in plain Java | Crash-safe checksummed journal; state rebuilt by replay; no runtime dependencies |
| [**DriveDesk**](https://github.com/KareemPascal/drivedesk-car-rental) | Java Swing + SQLite car rental app | 16 simultaneous bookings, exactly one wins; PBKDF2 passwords; permissions checked in the service layer |
| [**Dodgem AI**](https://github.com/KareemPascal/dodgem-alphabeta-ai) | C++20 board game with a minimax + alpha-beta AI and an SFML GUI | CMake build, unit tests |
| [**The Last Vaccine**](https://github.com/KareemPascal/last-vaccine-unity-platformer) | C# gameplay code of a four-level Unity platformer | 76 per-level scripts merged into 26; engine-free, unit-tested game rules |

**Languages & tools:** Python, PyTorch, scikit-learn, LangGraph, YOLOv8 ·
JavaScript/React, Firebase · Dart/Flutter · Java, SQLite · C++ ·
C#, Unity · Git, CMake, Maven

---

<sub>All code in these repositories is © Kareem Pascal, All Rights Reserved.
It is published so that it can be read and evaluated; see each repository's
LICENSE. Datasets and third-party components keep their own licences.</sub>
