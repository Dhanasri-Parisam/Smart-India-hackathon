                      ┌────────────────────────────────┐
                      │ THESAURUS CONSTRUCTION FROM TEXT│
                      └────────────────────────────────┘
                                   │
      ┌────────────────────────────┼────────────────────────────┐
      │                            │                            │
      ▼                            ▼                            ▼
┌───────────────┐        ┌─────────────────┐          ┌────────────────────┐
│ 1. VOCABULARY │        │ 2. SIMILARITY   │          │ 3. ORGANIZATION     │
│ CONSTRUCTION  │        │  COMPUTATION    │          │   (CLUSTERING)      │
└───────────────┘        └─────────────────┘          └────────────────────┘
      │                            │                            │
      │                            │                            │
      ▼                            ▼                            ▼
────────────────────       ────────────────────       ─────────────────────────
A) Select Document Set     Cosine Similarity          Build hierarchy of terms
• Large & representative   = co-docs / sqrt(f1*f2)    using clustering
• Decide specificity       Dice Similarity            • Similar items → same cluster
                           = co-docs / (f1+f2)        • Dissimilar → different clusters
────────────────────       ────────────────────       ─────────────────────────
      │
      ▼
B) Term Evaluation
─────────────────────────────────────────────────────────────
1. Frequency Method  
• Low → useless  
• High → too common  
• Middle → best  
• Group very low freq terms  
─────────────────────────────────────────────────────────────
2. Discrimination Value (DV)  
DV(k) = AvgSim(without k) – AvgSim(with k)  
• High DV → good index term  
─────────────────────────────────────────────────────────────
3. Poisson Model  
• Trivial terms → follow Poisson  
• Important terms → deviate from Poisson  
─────────────────────────────────────────────────────────────
      │
      ▼
C) Phrase Construction  
─────────────────────────────────────────────────────────────
(i) Salton & McGill  
• Co-occurrence threshold  
• Compute cohesion → qualify as phrase  
─────────────────────────────────────────────────────────────
(ii) Choueka  
• Select phrase length  
• Remove trivial boundaries  
• Remove high-frequency nontrivial words  
• Merge sub-expressions  
─────────────────────────────────────────────────────────────

