# Fusion Strategy Analysis
Multimodal Emotion Recognition — SEED-IV Dataset

---

## 1. Problem Context

We are working on multimodal emotion recognition using the SEED-IV dataset with:

- EEG features: 310-dimensional Differential Entropy (DE)
- Eye-tracking features: 31-dimensional
- Window-based samples (~37,000)

The inputs are *pre-extracted features*, not raw signals.

### Goal
Determine the optimal fusion strategy to combine EEG and eye-tracking modalities.

---

## 2. When Should Fusion Be Used?

Fusion is necessary when:

- Multiple modalities provide *complementary information*
- A single modality is insufficient for high accuracy
- Features are already extracted (as in our case)

### Observations from Feature Analysis (Stage 3)

- EEG:
  - 93.9% features are statistically significant
  - High redundancy (474 highly correlated pairs)
  - Strong *subject-specific bias* (clusters by subject, not emotion)

- Eye:
  - 100% features are significant
  - Low redundancy
  - More *stable and subject-independent*

### Conclusion

- EEG = high-dimensional, powerful but noisy  
- Eye = compact, stable, reliable  

👉 Fusion is required to combine strengths and compensate weaknesses.

---

## 3. Fusion Strategies Comparison

### 3.1 Early Fusion (Raw Data Fusion) ❌

*Definition:* Combine raw signals before feature extraction

*Why NOT suitable:*
- We do not have raw signals (only features)
- EEG and eye data have different structures
- Not applicable in this setup

---

### 3.2 Decision-Level Fusion (Late Fusion) ⚠️

*Definition:* Train separate models and combine predictions

*Pros:*
- Simple implementation
- Works when modalities are independent

*Cons:*
- No interaction between EEG and Eye features
- Loses complementary information
- Lower performance compared to feature-level fusion

---

### 3.3 Feature-Level Fusion (Intermediate Fusion) ✅

*Definition:* Combine feature vectors before model training

*Pros:*
- Captures inter-modal relationships
- Allows model to learn complementary patterns
- Best suited for pre-extracted features

*Cons:*
- Requires handling feature imbalance (310 vs 31)

---

## 4. Evidence from Research Papers

| Paper | Method | Result | Key Insight |
|------|-------|--------|------------|
| Zheng et al., 2014 | Feature vs Decision Fusion | 73.59% vs 72.98% | Feature-level fusion performs better |
| Yang et al., 2024 (EEANet) | Attention-based Feature Fusion | 92.26% | Cross-modal attention improves performance |
| Fu et al., 2023 (MFFNN) | Feature Fusion + Attention | 87.32% | Captures complementary information |
| Wang et al., 2025 | Cross-modal Attention | 90.62% | Alignment between modalities is critical |
| Song et al., 2024 | Cosine-loss Feature Fusion | 91.16% | Feature balancing improves accuracy |
| Chen et al., 2015 | Feature vs Decision Fusion | Significant improvement | Feature fusion outperforms non-fusion |

### Key Takeaway

👉 Feature-level fusion consistently outperforms decision-level fusion  
👉 Attention mechanisms further improve performance  

---

## 5. Key Insights from Our Data

### 5.1 Feature Quality

- Majority of EEG and all Eye features are discriminative
- Data is *information-rich*, not the bottleneck

---

### 5.2 Major Problem: EEG Subject Bias

- EEG clusters by subject (not emotion)
- Causes poor cross-subject generalization

---

### 5.3 Feature Imbalance

- EEG: 310 features (dominates)
- Eye: 31 features (gets ignored in naive fusion)

---

### 5.4 Redundancy

- EEG: high correlation → needs reduction
- Eye: near-duplicate features (e.g., eye_4 ≈ eye_5)

---

## 6. Final Fusion Strategy (Chosen)

### ✅ Feature-Level Fusion with Attention

---

## 7. Why This Strategy?

### 1. Captures Complementarity
- EEG provides deep neural signals  
- Eye provides behavioral signals  

---

### 2. Handles Imbalance
- Attention mechanism assigns weights to important features  
- Prevents EEG from dominating Eye features  

---

### 3. Reduces Noise Impact
- Attention focuses on discriminative features  
- Suppresses redundant or noisy EEG signals  

---

### 4. Strong Research Support
- Multiple recent papers confirm superiority  
- Attention-based fusion is state-of-the-art  

---

## 8. Implementation Plan

### Step 1 — EEG Reduction
- Apply PCA: 310 → ~24 features (95% variance)  
OR  
- Select top 50 most significant features  

---

### Step 2 — Eye Feature Cleaning
- Remove redundant features:
  - Drop eye_5 (duplicate of eye_4)
  - Drop eye_9 (duplicate of eye_8)

---

### Step 3 — Feature Fusion
- Concatenate:
  - EEG (reduced) + Eye (cleaned)

---

### Step 4 — Model Training
- Start with MLP (baseline)
- Then implement attention-based fusion

---

### Step 5 — Advanced Improvement (Optional)
- Add cross-modal attention
- Explore transformer-based fusion

---

## 9. When NOT to Use Each Fusion

### Early Fusion ❌
- No raw data available
- Modalities incompatible

---

### Decision-Level Fusion ⚠️
Use only when:
- Modalities must be processed independently
- Computational simplicity is required

---

### Feature-Level Fusion ✅
Use when:
- Features are pre-extracted (our case)
- Modalities are complementary
- Interaction between features is important

---

## 10. Final Conclusion

- Feature-level fusion is the optimal strategy for this setup  
- Attention-based fusion further improves performance  
- EEG requires dimensionality reduction due to redundancy and subject bias  
- Eye features provide stable complementary information  

👉 A properly designed feature-level fusion model is expected to significantly outperform single-modality approaches.

---
