# voice-agent
A real-time Voice AI assistant built using LiveKit, OpenAI GPT-4O, ElevenLabs, and Silero VAD. The assistant listens to your voice, understands your request, generates an response, and speaks back normally.
# Architecture
User Speaks
|
OpenAI Speech-to-text(STT)
|
OpenAI GPT-4o(LLM)
|
ElevenLabs Text-to-speech(TTS)
|
Audio response to user
# How it works
1. The user speaks into the microphone.
2. Silero VAD detects when speech starts and ends.
3. OpenAI STT converts speech to text.
4. GPT-4o processes the user's request and generates a response.
5. ElevenLabs converts the response into natural speech.
6. The assistant plays the audio back to the user in real time.
