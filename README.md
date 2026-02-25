# SingInk Inquiry Automation System (Rebuild)

## Overview

This project is a rebuild of a WhatsApp inquiry automation system originally developed in the [2TByte/inquirysystem](https://github.com/2TByte/inquirysystem) repository.  

The previous version was created by Dante, Caylan, Leon, and Travis (me). This rebuild focuses on improving code structure, modularity, and maintainability while keeping the core functionality intact.

The goal is to make handling customer messages faster and more consistent.

---

## What It Does

- Reads incoming WhatsApp messages automatically  
- Checks messages against a predefined keyword dictionary  
- Categorizes messages and sends responses for common queries  
- Uses a fallback processor for messages that don’t match the dictionary  

This two-layer approach ensures common inquiries are handled quickly, while unusual messages are still processed properly.

---

## Tech Stack

- **Python** for backend logic  
- **Flask** for the web server  
- **Twilio API** for WhatsApp integration  
- **Cloudflared** to expose the local server for testing  
- **HTML/CSS** for a basic dashboard if needed  

---

## Project Structure

singink-inquiry-automation-rebuild/
├── app.py                 # Main Flask app
├── config.py              # Environment variables & settings
├── requirements.txt       # Python dependencies
├── services/              # Core logic
│   ├── dictionary_engine.py   # Keyword-based processing
│   ├── fallback_processor.py  # Handles messages not in the dictionary
│   └── inquiry_router.py      # Routes messages and triggers responses
├── templates/             # HTML templates
│   └── dashboard.html
├── static/                # CSS, JS, images
│   └── styles.css
└── README.md

---

## Running the Project Locally

1. **Create and activate a virtual environment**

python -m venv venv

# Mac/Linux
source venv/bin/activate
# Windows
venv\Scripts\activate

2. **Install dependencies**

pip install -r requirements.txt

3. **Add your environment variables**

Create a .env file with:

env
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
GEMINI_API_KEY=

4. **Run the Flask app**

python app.py

5. **Expose your local server for Twilio (testing)**

cloudflared tunnel --url http://localhost:5000

Update your Twilio webhook with the HTTPS link provided by Cloudflared.

## Why This Rebuild

This version improves on the original by:

* Organizing the code in a clear, modular structure
* Making it easier to maintain and extend
* Keeping sensitive information out of the repository
* Separating logic for keyword processing and fallback handling

It keeps the same core functionality as the previous version but is cleaner and more structured for future development.

---

## Previous Version

**Repository:** [2TByte/inquirysystem](https://github.com/2TByte/inquirysystem)
**Contributors:** Dante, Caylan, Leon, Travis (me)

This rebuild is based on that version but reorganized and updated for portfolio purposes.

---

## Author

Travis

This rebuild is for learning and portfolio purposes, not an official SingInk product.
