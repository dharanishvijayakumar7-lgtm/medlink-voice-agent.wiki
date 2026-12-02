```mermaid
flowchart TD
    A["Caller - Feature Phone / Landline"]
    B["LiveKit SIP and WebRTC"]
    C["Noise Cancellation and Echo Guard"]
    D["Sarvam Saaras v3 - STT"]
    E["Conversation Guards"]

    subgraph MedLink["MedLink Multi-Agent System"]
        F["Intake Agent"]
        G["Triage Agent"]
        H["Recommendation Agent"]
        I["Escalation Agent"]
        F --> G
        G -->|Non-urgent| H
        G -->|Urgent / Emergency| I
    end

    J["Output Safety Guardrails"]
    K["Sarvam Bulbul v3 - TTS"]
    L["Audio Leveller"]
    M[("PostgreSQL")]
    N[("Firebase Firestore")]

    A --> B --> C --> D --> E --> F
    H --> J
    I --> J
    J --> K --> L --> A
    MedLink -->|Call Completion| M
    MedLink -->|Call Summary| N
```