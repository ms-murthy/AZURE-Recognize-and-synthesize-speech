# 🎙️ Azure: Recognize and Synthesize Speech

A Python voice messaging assistant built with **Azure AI Speech** in a **Microsoft Foundry** project. It does two things:

- **Text-to-Speech (TTS):** turns a typed greeting into a natural-sounding audio file (`greeting.wav`) using an HD neural voice.
- **Speech-to-Text (STT):** transcribes recorded voice messages into text for logging, analytics, or further processing.

![Architecture Diagram](screenshots/1-Architecture_Diagram.png)

---

## 📌 Table of Contents

- [Scenario](#-scenario)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Setup and Configuration](#-setup-and-configuration)
- [Implementation](#-implementation)
- [Running the Application](#-running-the-application)
- [Results](#-results)
- [Cost Estimate](#-cost-estimate)
- [Clean Up Resources](#-clean-up-resources)
- [Key Learnings](#-key-learnings)
- [Future Enhancements](#-future-enhancements)
- [References](#-references)

---

## 🧩 Scenario

The setting is a digital communications company that needs a voice messaging assistant. The application must:

1. Generate audio messages from text input, such as voicemail greetings and user notifications.
2. Transcribe recorded voice messages into text so they can be logged, searched and analyzed.

---

## 🏗️ Architecture

| Flow | Input | Azure AI Speech | Output |
|------|-------|-----------------|--------|
| Text-to-Speech | Text greeting typed by the user | `SpeechSynthesizer` with the `en-US-Serena:DragonHDLatestNeural` voice | `greeting.wav` audio file |
| Speech-to-Text | `.wav` voice messages in `messages/` | `SpeechRecognizer` (`recognize_once_async`) | Transcribed text printed to the console |

**End-to-end flow:**
1. A Microsoft Foundry project provides the Azure AI Speech resource.
2. The Python app (VS Code) connects to the resource's endpoint using **Microsoft Entra ID** (`DefaultAzureCredential`), so no API keys are stored in code.
3. The user chooses an option from a menu: record a greeting, transcribe messages, or exit.
4. The outputs are checked against `ResultReason` codes.
5. The Azure resources are deleted afterwards to avoid ongoing charges.

---

## 🛠️ Tech Stack

| Category | Tools |
|----------|-------|
| Cloud platform | Microsoft Azure, Microsoft Foundry |
| AI service | Azure AI Speech (TTS and STT) |
| Language | Python 3.1x |
| SDKs and libraries | `azure-cognitiveservices-speech`, `azure-identity`, `python-dotenv`, `playsound3` |
| Authentication | Microsoft Entra ID (`DefaultAzureCredential`) through the Azure CLI (`az login`) |
| Dev environment | Visual Studio Code, Python venv, Git, Windows VM |

---

## 📁 Project Structure

```
Labfiles/04-azure-speech/Python/voice-mail/
├── messages/
│   ├── message_1.wav      # Sample voice message 1
│   └── message_2.wav      # Sample voice message 2
├── .env                   # Configuration (Foundry endpoint)
├── requirements.txt       # Python dependencies
└── voice-mail.py          # Main application
```

![Application Code Files](screenshots/03-Application_Code_Files.png)

---

## ✅ Prerequisites

- An Azure account (free tier or paid)
- A Windows VM, or a local machine, with **Python 3.1x**, **Git**, **VS Code** and the **Azure CLI** installed
- The Python extension for VS Code

---

## ⚙️ Setup and Configuration

### 1. Create a Microsoft Foundry project
Create a Foundry project. It provisions the Azure AI Speech resource and its endpoint.

![Create Microsoft Foundry Project](screenshots/02-Create_Microsoft_Foundry_Project.png)

### 2. Clone the repository
In VS Code, open the command palette (`Ctrl+Shift+P`), run **Git: Clone**, and clone:
```
https://github.com/k21academyuk/mslearn-ai-language
```
Then go to `Labfiles/04-azure-speech/Python/voice-mail`.

### 3. Create a virtual environment and install dependencies
```bash
python -m venv labenv
.\labenv\Scripts\activate
pip install -r requirements.txt
```

![Install Requirements](screenshots/04-Requirements.txt.png)

### 4. Configure the `.env` file
Set the Cognitive Services endpoint of your Foundry resource:
```env
FOUNDRY_ENDPOINT=https://{YOUR_FOUNDRY_RESOURCE}.cognitiveservices.azure.com/
```
> The resource name usually takes the form `{project_name}-resource`.

---

## 💻 Implementation

### 1. Import namespaces
```python
# import namespaces
from azure.identity import DefaultAzureCredential
import azure.cognitiveservices.speech as speech_sdk
```
![Import Namespaces](screenshots/05-Import_Namespaces.png)

### 2. Create the speech configuration with Entra ID authentication
```python
# Create speech_config using Entra ID authentication
credential = DefaultAzureCredential()
speech_config = speech_sdk.SpeechConfig(
    token_credential=credential,
    endpoint=foundry_endpoint)
```
![Create Speech Config](screenshots/06-Create_Speech-Config.png)

### 3. Synthesize speech (Text-to-Speech)
The `record_greeting` function reads a greeting from the user and saves it as audio.

![Record Greeting Function](screenshots/07-record-greeting-function.png)

```python
output_file = "greeting.wav"
audio_config = speech_sdk.audio.AudioOutputConfig(filename=output_file)
speech_config.speech_synthesis_voice_name = "en-US-Serena:DragonHDLatestNeural"
speech_synthesizer = speech_sdk.SpeechSynthesizer(
    speech_config=speech_config,
    audio_config=audio_config
)
result = speech_synthesizer.speak_text_async(greeting_message).get()
if result.reason == speech_sdk.ResultReason.SynthesizingAudioCompleted:
    print(f"Greeting recorded and saved to {output_file}")
    speech_synthesizer = None  # Release the synthesizer resources
else:
    print("Error recording greeting: {}".format(result.reason))
```
![Synthesize Greeting Message](screenshots/08-synthesize_greeting_message.png)

### 4. Recognize speech (Speech-to-Text)
The `transcribe_messages` function loops through each file in `messages/` and transcribes it.
```python
# Transcribe the audio file
audio_config = speech_sdk.audio.AudioConfig(filename=file_path)
speech_recognizer = speech_sdk.SpeechRecognizer(
    speech_config=speech_config,
    audio_config=audio_config
)
result = speech_recognizer.recognize_once_async().get()
if result.reason == speech_sdk.ResultReason.RecognizedSpeech:
    print(f"Transcription: {result.text}")
else:
    print("Error transcribing message: {}".format(result.reason))
```
![Transcribe Audio File](screenshots/09-Transacribe_audio_file.png)

---

## ▶️ Running the Application

Sign in to Azure, then run the app:
```bash
az login
python voice-mail.py
```
> If you have subscriptions in more than one tenant, use `az login --tenant <TENANT_ID>`.

![Run voice-mail.py](screenshots/10-voice-mail.py.png)

The app shows a menu:
```
Choose an option:
1: Record a greeting
2: Transcribe messages
3: Exit
```

---

## 📊 Results

### Option 1: Record a greeting (TTS)
Input: *"Hi. The person you called is not available right now. Leave a message."*
Output: `greeting.wav`, which can be played back in VS Code.

![Greeting WAV File](screenshots/11-greeting-wav_file.png)

### Option 2: Transcribe messages (STT)
Each message is played back and transcribed:
```
Transcribing message_1.wav...
Transcription: Hi, this is Ava. Just calling to remind you about your appointment tomorrow...

Transcribing message_2.wav...
Transcription: Hi, Adam here. Are you still on for coffee this afternoon?
```
![Transcribe Messages](screenshots/12-Transcribe_messages.png)

### Option 3: Exit
![Exit Application](screenshots/13-exit_voice-mail_application.png)

---

## 💰 Cost Estimate

Total: **about $0.40 for about 30 minutes**

| Component | Assumption | Approx. cost |
|-----------|------------|--------------|
| TTS (Neural HD voice) | About 100 characters at $22 per 1M characters | ~$0.002 |
| STT (Standard) | About 5 minutes of audio at $1 per audio hour | ~$0.08 |
| Windows VM (2 vCPU, B2ms-like) | 0.5 hours at about $0.64/hour | ~$0.32 |

---

## 🧹 Clean Up Resources

To avoid ongoing charges:
1. Open the **Azure portal** and go to the resource group used for this project.
2. Select **Delete resource group**.
3. Enter the resource group name to confirm. Deletion can take 20–30 minutes.

---

## 🧠 Key Learnings

- **Keyless authentication:** `DefaultAzureCredential` with Entra ID avoids hardcoding API keys, which is the pattern to use in production.
- **Checking results:** checking `ResultReason` (`SynthesizingAudioCompleted`, `RecognizedSpeech`) means failures are reported instead of passing silently.
- **Resource lifecycle:** releasing the synthesizer and deleting cloud resources keeps the app stable and the costs low.
- **Cost awareness:** TTS is billed per character and STT per audio hour, so estimate usage before scaling.
- **Choosing a recognition method:** `recognize_once` suits short clips. Longer recordings need continuous recognition.

---

## 🚀 Future Enhancements

- [ ] Continuous recognition for long audio files
- [ ] Speech translation for voicemail in several languages
- [ ] LLM-based summarization and intent detection on transcripts
- [ ] SSML to control voice style, pitch and speaking rate
- [ ] Save transcripts to a database or Azure Blob Storage
- [ ] A web or REST API front end

---

## 📚 References

- [What is Microsoft Foundry?](https://learn.microsoft.com/en-us/azure/ai-studio/what-is-ai-studio)
- [Microsoft Foundry Documentation](https://learn.microsoft.com/en-us/azure/ai-studio/)
- [Azure Speech Documentation](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/)
- [Synthesize speech from text](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/how-to-speech-synthesis)

---

## 🙏 Acknowledgements

Built as part of a hands-on lab from **K21Academy**. The starter code comes from the [mslearn-ai-language](https://github.com/k21academyuk/mslearn-ai-language) repository.

---

## 👤 Author

**Narasimha Murthy** — AI/ML Engineer
🔗 LinkedIn: [ms-murthy](https://linkedin.com/in/mmurthy)
🔗 GitHub: [ms-murthy](https://github.com/ms-murthy)

⭐ If you found this project useful, consider giving it a star!
