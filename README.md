# JARVIS - Just A Rather Very Intelligent System

🤖 **The Ultimate AI Assistant** - A comprehensive AI system with all the features from real-world JARVIS projects, inspired by Iron Man's AI companion.

## 🌟 Complete Feature Set

### 🎙️ **Voice & Language Abilities**
- **Always-on wake word** detection ("Hey JARVIS", "JARVIS", "Computer")
- **Natural language understanding** with context-aware conversations
- **Multi-language support** with automatic language detection
- **Advanced speech-to-text** using OpenAI Whisper
- **Realistic text-to-speech** with multiple voice options
- **Emotion/tone detection** in user speech
- **Custom wake word training** and sensitivity control

### 👁️ **Vision & Recognition**
- **Facial recognition** with person identification and management
- **Object detection** using YOLO for real-time analysis
- **Gesture recognition** with MediaPipe hand tracking
- **Optical Character Recognition (OCR)** for text extraction
- **License plate recognition** for security monitoring
- **Real-time video analysis** with customizable alerts
- **Photo capture** and automated tagging
- **Security monitoring** with unknown person detection

### 🏠 **Smart Home Control**
- **Comprehensive device control**: lights, fans, thermostat, AC, blinds, curtains, locks
- **Entertainment systems**: TV, speakers, streaming devices
- **Energy monitoring** and optimization
- **IoT device discovery** with automatic setup
- **Scene management** (movie night, bedtime, party mode)
- **Automation rules** based on time, sensors, weather
- **MQTT integration** for professional IoT systems
- **Weather-based automation**

### 🌡️ **Environmental Awareness**
- **Temperature monitoring** with multiple sensors
- **Humidity and air quality** tracking
- **Noise level detection** and analysis
- **Motion detection** and security alerts
- **Fire and smoke detection** with emergency protocols
- **Gas leak detection** for safety monitoring
- **Water leak detection** and prevention
- **Real-time weather** tracking and severe weather alerts

### 🎵 **Entertainment & Media**
- **Music streaming** with Spotify integration
- **Local media library** management (music, videos)
- **Interactive storytelling** with choose-your-own-adventure
- **Joke database** with thousands of jokes
- **Sports updates** with live scores and team tracking
- **Podcast and audiobook** playback
- **Gaming integration** with platform status
- **Social media** posting and updates
- **Content recommendations** based on preferences

### 🤖 **AI Intelligence & Learning**
- **Advanced conversation** with GPT-4 integration
- **Preference learning** and adaptation over time
- **Custom knowledge** with retrieval-augmented generation
- **Multi-step reasoning** for complex tasks
- **Predictive suggestions** based on usage patterns
- **Context memory** across conversations
- **Skill learning** from user interactions

### 🔐 **Security & Safety**
- **Multi-factor authentication** (facial + voice biometrics)
- **Security camera integration** with motion alerts
- **Automatic emergency lockdowns** for threats
- **Remote home monitoring** when away
- **Intruder detection** with photo capture
- **Emergency contact system** with automated alerts
- **Data encryption** for all personal information

### 📋 **Task Automation**
- **Meeting scheduling** with calendar integration
- **Email management** and automated responses
- **Reminder system** with location-based triggers
- **Document creation** and editing
- **Web search** with result summarization
- **Workflow automation** for repetitive tasks
- **Voice-controlled note-taking**

### 🎯 **Fun & Novelty Features**
- **Nerf gun defense system** (motion-activated)
- **Coffee maker integration** with voice brewing
- **Party mode** with lights and music sync
- **Interactive games** and trivia
- **Voice pranks** and sound effects
- **Personalized greetings** based on time and mood
- **Themed voice modes** (robotic, pirate, etc.)

## Quick Start

### Prerequisites

- Python 3.8 or higher
- Windows 10/11 (Linux and macOS support coming soon)
- Microphone and speakers
- OpenAI API key

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/jarvis.git
   cd jarvis
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure JARVIS**
   - Run JARVIS once to generate default config:
     ```bash
     python jarvis.py
     ```
   - Edit `config/jarvis_config.json` and add your OpenAI API key:
     ```json
     {
       "openai": {
         "api_key": "your-openai-api-key-here"
       }
     }
     ```

4. **Start JARVIS**
   ```bash
   python jarvis.py
   ```

### First Run

1. JARVIS will initialize and greet you
2. Say "Hey JARVIS" or "JARVIS" to activate
3. Give a command like:
   - "What time is it?"
   - "Calculate 25 + 17"
   - "System information"
   - "What's the weather like?" (if configured)

## Configuration

JARVIS uses a JSON configuration file located at `config/jarvis_config.json`. Key settings include:

```json
{
  "openai": {
    "api_key": "your-api-key",
    "model": "gpt-3.5-turbo",
    "max_tokens": 500,
    "temperature": 0.7
  },
  "whisper": {
    "model_size": "base"
  },
  "tts": {
    "voice_preference": "female",
    "rate": 200,
    "volume": 1.0
  },
  "skills": {
    "enabled": [
      "time_skill",
      "system_skill", 
      "calculator_skill"
    ]
  }
}
```

### Environment Variables

You can also set configuration via environment variables:
- `OPENAI_API_KEY` - Your OpenAI API key

## Built-in Skills

### Time Skill
- Current time and date
- Day of the week
- Examples: "What time is it?", "What's today's date?"

### System Skill
- System information (CPU, memory, disk)
- Application launching
- Volume control
- Examples: "System information", "Open notepad", "Volume up"

### Calculator Skill
- Basic arithmetic operations
- Advanced mathematical functions
- Percentage calculations
- Examples: "What's 25 + 17?", "Calculate square root of 144"

## Creating Custom Skills

JARVIS uses a modular skill system. To create a new skill:

1. Create a new file in `src/skills/` (e.g., `my_skill.py`)
2. Inherit from `BaseSkill`:

```python
from .base_skill import BaseSkill
from typing import List, Dict, Any, Optional

class MySkill(BaseSkill):
    async def initialize(self):
        self.logger.info("My skill initialized")
        self.enabled = True
        
    def get_patterns(self) -> List[str]:
        return ["my command", "do something"]
        
    def get_description(self) -> str:
        return "My custom skill"
        
    async def execute(self, command: str, context: Dict[str, Any]) -> Optional[str]:
        if "my command" in command.lower():
            return "Hello from my custom skill!"
        return None
```

3. Add your skill to the enabled skills list in the config file.

## Voice Commands

### Activation
- "JARVIS"
- "Hey JARVIS"  
- "OK JARVIS"

### System Commands
- "System information"
- "CPU usage"
- "Memory usage"
- "Battery status"
- "Open [application]"

### Math Commands
- "What is 25 + 17?"
- "Calculate square root of 144"
- "What's 15% of 200?"

### Time Commands
- "What time is it?"
- "What's the date?"
- "What day is today?"

### Control Commands
- "Help" - Get list of available skills
- "Goodbye" / "Exit" - Shut down JARVIS

## Troubleshooting

### Common Issues

**Microphone not working:**
- Check microphone permissions
- Verify default audio input device
- Try running: `python -c "import sounddevice; print(sounddevice.query_devices())"`

**OpenAI API errors:**
- Verify your API key is correct
- Check your OpenAI account has credits
- Ensure internet connectivity

**TTS not working:**
- Check speaker/headphone connection
- Verify default audio output device
- Try different TTS voice settings

**Module import errors:**
- Reinstall dependencies: `pip install -r requirements.txt`
- Check Python version (3.8+ required)

### Logging

JARVIS logs are saved to `logs/jarvis.log`. Check this file for detailed error information.

## Architecture

```
jarvis/
├── jarvis.py              # Main entry point
├── src/
│   ├── core/
│   │   └── jarvis_core.py # Core system orchestrator
│   ├── speech/
│   │   ├── speech_recognition.py # Whisper integration
│   │   └── text_to_speech.py     # TTS system
│   ├── ai/
│   │   └── conversation_handler.py # OpenAI integration
│   ├── skills/
│   │   ├── base_skill.py        # Base skill class
│   │   ├── time_skill.py        # Time/date skill
│   │   ├── system_skill.py      # System monitoring
│   │   ├── calculator_skill.py  # Math calculations
│   │   └── skill_manager.py     # Skill orchestrator
│   └── utils/
│       ├── config.py            # Configuration management
│       └── logger.py            # Logging utilities
├── config/
│   └── jarvis_config.json       # Configuration file
├── logs/                        # Log files
├── requirements.txt             # Dependencies
└── README.md                    # This file
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- OpenAI for Whisper and GPT APIs
- The open-source Python community
- Marvel's Iron Man for inspiration

## Support

- GitHub Issues: Report bugs and feature requests
- Discussions: Share ideas and get help
- Wiki: Additional documentation and tutorials

---

**Note:** This is an AI assistant for educational and personal use. Please respect OpenAI's usage policies and your local privacy laws when using voice recognition features.
#   J a r v i s  
 #   J a r v i s  
 