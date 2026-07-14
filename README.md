# Voice-Agent
A real-time Voice AI assistant built using LiveKit, OpenAI GPT-4O, ElevenLabs, and Silero VAD. The assistant listens to your voice, understands your request, generates an response, and speaks back normally.
# Architecture
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/5d24769e-aa40-426b-95b1-8e336d154b97" />


# How it works
1. The user speaks into the microphone.
2. Silero VAD detects when speech starts and ends.
3. OpenAI STT converts speech to text.
4. GPT-4o processes the user's request and generates a response.
5. ElevenLabs converts the response into natural speech.
6. The assistant plays the audio back to the user in real time.
# Available voice agents
<img width="320" height="160" alt="image" src="https://github.com/user-attachments/assets/7365befc-f68e-449b-89f8-f5332114b8ea" />

Example:

tts = elevenlabs.TTS(
voice_id="CwhRBWXzGAHq8TQ4Fs17"
)



