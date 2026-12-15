# Kareem Zakaria

Software and machine-learning engineer. I like taking a project past "it runs"
to "it's measured, tested and explained", which means finding the leak, the
silent failure or the wrong baseline and then fixing it.

## Projects

| Project | What it is | Highlights |
|---|---|---|
| [multi-agent-travel-planner](https://github.com/Kareemzakaria/multi-agent-travel-planner) | LangGraph multi-agent system that turns a travel request into a personalised day-by-day itinerary | Evaluated on the RealTravel benchmark with 5 metrics; model-size × temperature sweep; unit tests |
| [clinic-security-hardening](https://github.com/Kareemzakaria/clinic-security-hardening) | Security hardening of a React + Firebase clinic app | Field-level encryption, digital signatures, SET-style payments, least-privilege Firestore rules; 100 unit tests + 29 rules tests (17 fail on the original rules) |
| [egyptian-currency-detection](https://github.com/Kareemzakaria/egyptian-currency-detection) | YOLOv8n detector for Egyptian banknotes and coins on a dataset I built and labelled | Test mAP50 0.983 after finding and merging duplicate class labels (raw: 0.816) |
| [oxford-pets-transfer-learning](https://github.com/Kareemzakaria/oxford-pets-transfer-learning) | VGG16 vs DenseNet121 vs Swin-T on 37 pet breeds | Swin-T 93.5% with 73× fewer trainable parameters; McNemar tests instead of eyeballing accuracy |
| [online-shoppers-purchase-prediction](https://github.com/Kareemzakaria/online-shoppers-purchase-prediction) | Purchase-intent prediction from web sessions | Found that SMOTE-before-CV inflated Random Forest AUC (0.978 → 0.927 when fixed) |
| [smartfit-flutter-app](https://github.com/Kareemzakaria/smartfit-flutter-app) | Flutter workout planner and gym finder (MVVM, Firebase) | Consent-gated health data, owner-only Firestore rules, no secrets in the repo |
| [rmi-pubsub-notifications](https://github.com/Kareemzakaria/rmi-pubsub-notifications) | Topic-based publish/subscribe over Java RMI | Dead-subscriber eviction, no lock held during remote calls, end-to-end RMI test |
| [dodgem-ai-cpp](https://github.com/Kareemzakaria/dodgem-ai-cpp) | C++20 board game with a minimax + alpha-beta AI and an SFML GUI | CMake build, unit tests |

**Languages & tools:** Python, PyTorch, scikit-learn, LangGraph, YOLOv8 ·
JavaScript/React, Firebase · Dart/Flutter · Java · C++ · Git, CMake, Maven

---

<sub>All code in these repositories is © Kareem Zakaria, All Rights Reserved.
It is published so that it can be read and evaluated; see each repository's
LICENSE. Datasets and third-party components keep their own licences.</sub>
