# Privacy Notice — ZERO IDE

## What Runs Locally vs. Cloud

ZERO IDE clearly separates **authentication**, **local code execution**, and **AI model inference**:

1. **Code & Files**:
   - Your source files remain on your local machine. ZERO IDE does not upload your repositories to any proprietary ZERO IDE cloud server.
2. **AI Inference**:
   - **Local Mode (Ollama)**: Prompts and code context stay 100% on your machine when connected to local Ollama.
   - **Cloud / Gateway Mode (OpenAI, Gemini, Anthropic, OpenRouter, OmniRoute)**: Prompts and relevant file snippets are sent directly to the API endpoint you configure using your own API key.
3. **Google Sign-In & Session Sync**:
   - ZERO IDE uses Firebase Authentication (`zeroide-9d4d7.web.app`) for Google Sign-In.
   - Only basic profile/session metadata (`uid`, `email`, `displayName`, `photoUrl`, `active`) is stored in the `ide_sessions` Firestore collection to keep sign-in/sign-out state synchronized between the official web portal and the desktop app.
   - Once signed in, the session is cached locally on your machine until you explicitly sign out from the IDE or the website.
