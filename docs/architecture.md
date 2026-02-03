# Teacher Emily — Architecture Overview

## High-Level Components
1. **Mobile Client (iOS/Android)**
   - Voice-first UI (push-to-talk or open mic)
   - Streaming audio capture
   - Playback of TTS responses
   - Minimal UI controls
   - Conversation transcript view (optional)

2. **Backend Services**
   - **Auth Service**: user identity, device binding, token refresh
   - **Profile Service**: onboarding data, mother tongue, goals, level
   - **Conversation Memory Service**: topics, repeated mistakes, confidence level
   - **Subscription Service**: pricing rules, trial enforcement, region billing
   - **Notification Service**: “call invite” push notifications

3. **AI Orchestration Layer**
   - Session manager (turn-taking, timeouts, streaming)
   - LLM router (teacher persona, correction policy)
   - Error detection layer (grammar, pronunciation, unnatural phrasing)
   - Mother-tongue explanation module
   - Safety and rate limiting

4. **Speech Stack**
   - Speech-to-text (streaming)
   - Text-to-speech (natural female voice)

## Data Flow
1. Mobile client streams audio to STT.
2. Transcription is streamed to AI Orchestration.
3. Orchestration queries memory and error detection.
4. LLM generates response with correction + bilingual explanation.
5. Response is sent to TTS and streamed back to client.
6. Memory service updates user profile and mistake tracking.

## Key Design Principles
- **Low latency**: short, conversational turns
- **Human-like interaction**: no teacher-app tone
- **Personalization**: adapt to user confidence and history
- **Voice-first**: minimal UI, maximal conversation

## Privacy & Security
- Encrypt user data at rest and in transit
- Minimize data retention for audio
- Provide clear user consent for audio processing

## Observability
- Latency metrics for STT/LLM/TTS
- Conversation quality scoring
- Correction acceptance rate
- Subscription churn analytics
