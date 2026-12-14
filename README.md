### Seshu Kumar Thota

I lead the team behind Blue Dart's (DHL Group) EDI integration platform, which carries **18M+ shipment status updates a day** for ~400 partners on Java, Spring Boot and Apache Camel.

Outside work, I build **on-device AI** end to end, from hand-written phone kernels to trained models and the apps that use them, and I do **mechanistic interpretability** research.

#### What I'm building

| | |
| --- | --- |
| [**aether-infer**](https://github.com/seshuthota/aether-infer) | An LLM inference engine for phones, written from scratch in Rust. Hand-written kernels for the Snapdragon CPU, Adreno GPU and Hexagon NPU, each verified against PyTorch and llama.cpp. Gemma 4 decodes at 2.1× llama.cpp's speed on the same phone, and a 15B mixture-of-experts model runs in 3 GB of RAM. |
| [**aether-chat**](https://github.com/seshuthota/aether-chat) | An Android app for private, offline AI on that engine: chat and full-duplex voice conversation, with nothing leaving the phone. |
| [**latent-gambit**](https://github.com/seshuthota/latent-gambit) | Interpretability research on Leela Chess Zero: the 30 units that make the network drop tactics it has found, the same mechanism in 6 networks, and a fix worth +97 Elo. Paper in preparation. |
| [**morphix**](https://github.com/seshuthota/morphix) | An Android app users reshape by asking. Screens, theme and workflows are a versioned definition, and an LLM agent can only propose validated changes, with undo. |
| [**drift**](https://github.com/seshuthota/drift) | An Android keyboard with my own on-device models: a 1.08 MB swipe-typing model trained from scratch (89.4% top-1), next-word prediction, and offline voice input. |
| [**Flow-SponsorML**](https://github.com/seshuthota/Flow-SponsorML) | A 17M-parameter sponsor-segment detector that runs on the phone, used by the Flow video app and by Morphix. |
| [**argus**](https://github.com/seshuthota/argus) | A sabotage-risk evaluation harness for LLM agents: 39 multi-turn scenarios across 8 sabotage pathways, with auditable graders. |

#### Open source

- [Apache Camel](https://github.com/apache/camel): 3 merged PRs (camel-as2 HTTP proxy support, connection pooling, camel-core null-body handling)

#### Elsewhere

- Models: [huggingface.co/CuriousDragon](https://huggingface.co/CuriousDragon)
- Learning site for the engine: [seshuthota.github.io/Aether](https://seshuthota.github.io/Aether/)
- [LinkedIn](https://www.linkedin.com/in/thotaseshukumar) · seshukumar151@gmail.com
