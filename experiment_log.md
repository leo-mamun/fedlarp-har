# Experiment Log – fedlarp-har

<!-- Template:
## YYYY-MM-DD | Phase/Experiment name
- **লক্ষ্য:**
- **Config:**
- **Split:**
- **ফলাফল:** (শুধু actual output)
- **পর্যবেক্ষণ:**
- **পরের ধাপ:**
-->

## 2026-11-29 | Phase 1: Environment setup
- **লক্ষ্য:** Colab + Drive + GitHub workflow তৈরি
- **কী করলাম:** Repo clone, folder structure, README, .gitignore তৈরি
- **ফলাফল:** প্রথম commit GitHub-এ push হয়েছে
- **পরের ধাপ:** Phase 2 – PyTorch fundamentals

## 2026-12-03 | Phase 3-4 v2: Protocol A split + centralized baseline
- **লক্ষ্য:** Leakage-মুক্ত split (temporal + 1-window gap) আর নতুন centralized upper bound
- **Split:** Protocol A, train 6852 / val 1027 / test 2060 (gap-এ ফেলা 360)
- **Leakage:** সীমানায় ছোঁয়া জোড়া, পুরনো split 180 থেকে নতুন split 0
- **Config:** MLP 561-128-64-6, Adam lr=0.001, batch=64, epochs=30, seed=42
- **ফলাফল:** Best val acc 0.9659 (epoch 20) | Test acc 0.9602 | Macro-F1 0.9618
- **সবচেয়ে খারাপ subject:** 16 (0.8356)
- **Protocol B split:** তৈরি আর সেভ (split_B_21fl_9unseen.npz), পরে generalization পরীক্ষায়
- **পরের ধাপ:** FedAvg + Local-only (Protocol A split দিয়ে)
