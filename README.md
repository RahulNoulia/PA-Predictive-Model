<h3 align='center'>  Flow Diagram: Surescripts + AI Agent + PA Prediction + Submission </h3>
                    
<h4 align='center'> Prescription → AI Agent Pre-Check → ML Probability → RAG Policy Validation →
PA Required? → (Doctor decides alternative or proceed) → Surescripts → PA Submission → Payer Decision </h4>            
                    
                    ┌────────────────────────────┐
                    │   Prescriber (EMR / EHR)    │
                    └─────────────┬──────────────┘
                                  │
                                  │ 1. Doctor enters prescription
                                  ▼
                    ┌────────────────────────────┐
                    │  eRx Compose Screen (EMR)   │
                    └─────────────┬──────────────┘
                                  │
                                  │ 2. Trigger event (Drug + Plan selected)
                                  ▼
                    ┌────────────────────────────┐
                    │   AI Pre-Check Agent API    │
                    │   (RAG + ML Combo Model)    │
                    └─────────────┬──────────────┘
                                  │
       ┌────────────────────────────────────────────────────────────────┐
       │                           AI Agent Flow                       │
       │                                                                │
       │  3. Gather Input:                                              │
       │     - Drug (NDC / RxNorm)                                      │
       │     - Patient info                                             │
       │     - Diagnosis ICD10                                          │
       │     - Insurance Plan / BIN/PCN                                 │
       │     - Past meds (if accessible)                                │
       │                                                                │
       │  4. RAG Retrieval:                                             │
       │     - Pull payer formulary rules                               │
       │     - Pull PA criteria                                         │
       │     - Check step therapy / prior meds                          │
       │     - Retrieve clinical/policy docs from vector DB             │
       │                                                                │
       │  5. ML Model Prediction:                                       │
       │     - Approval probability                                     │
       │     - PA required (Yes/No)                                     │
       │     - Missing criteria scoring                                 │
       │                                                                │
       │  6. AI Agent Output:                                           │
       │     - pa_required = true/false                                 │
       │     - approval_probability (0–1)                               │
       │     - missing_docs (labs, failed therapy…)                     │
       │     - alternative_drugs (no PA required)                       │
       └────────────────────────────────────────────────────────────────┘
                                  │
                                  │ 7. AI response returns
                                  ▼
                    ┌────────────────────────────────┐
                    │   EMR displays AI results:      │
                    │   - “PA Required”                │
                    │   - “Approval chance: 78%”       │
                    │   - “Missing: LDL lab, failed    │
                    │      atorvastatin trial”         │
                    │   - “Try Rosuvastatin: No PA”    │
                    └────────────────────────────────┘
                                  │
                   ┌──────────────┴──────────────────┐
                   │                                  │
         8A. Doctor selects                   8B. Doctor proceeds
             Alternate Drug                       with same drug
       (No PA → Rx goes through)                 (PA required)
                   │                                  │
                   ▼                                  ▼

          ┌───────────────────────┐         ┌───────────────────────────┐
          │  Surescripts (eRx)     │         │ Surescripts PA Workflow   │
          │  Transaction Sent      │         │ (Real-Time Benefit Check) │
          └────────────┬──────────┘         └─────────────┬────────────┘
                       │                                    │
                       ▼                                    ▼
          ┌────────────────────────┐         ┌────────────────────────────┐
          │ Pharmacy Fills Rx      │         │ Payer: PA Required Status  │
          │ (Instant)              │         │ Returned via Surescripts   │
          └────────────────────────┘         └─────────────┬──────────────┘
                                                           │
                                                           │ 9. PA Req flagged
                                                           ▼
                                       ┌───────────────────────────────────┐
                                       │  PA Submission Module (Your App) │
                                       │   - Generate PA form             │
                                       │   - Auto-fill fields             │
                                       │   - Attach labs/notes            │
                                       │   - Send to payer portal         │
                                       └───────────────────┬──────────────┘
                                                           │
                                                           ▼
                                           ┌──────────────────────────────┐
                                           │   Prescriber Review & Sign   │
                                           │   (Surescripts or Fax/API)   │
                                           └──────────────────────────────┘
                                                           │
                                                           ▼
                                           ┌──────────────────────────────┐
                                           │    Payer Approves / Denies   │
                                           └──────────────────────────────┘
