 Simple Phishing URL Detector
A lightweight Python tool that detects potential phishing URLs using heuristic checks and keyword analysis. Ideal for quick validation of suspicious links in emails, messages, or web forms.
 Features
- Detects common phishing patterns (e.g., misleading domains, excessive subdomains)
- Flags URLs with known suspicious keywords
- Supports batch URL analysis via text input
- Simple command-line interface for fast usage
- Easily extendable for integration with web apps or GUIs
 How It Works
The detector uses a rule-based approach:
- Checks for IP-based URLs
- Flags URLs with `@`, `-`, or excessive dots
- Identifies suspicious keywords like `login`, `verify`, `secure`, etc.
- Compares domain against a whitelist (optional)
Installation
bash
git clone https://github.com/joshikaa2427-bot/phishing-url-detector.git
cd phishing-url-detector
python3 phishing_detector.py
Usage
bash
python3 phishing_detector.py
Enter a URL when prompted, or modify the script to analyze a list of URLs.
 Sample Output
Code
Enter URL: http://secure-login.paypa1.com

 Warning: This URL may be a phishing attempt.
Reason: Contains suspicious keyword 'login' and misleading domain 'paypa1.com'
 File Structure
Code
phishing-url-detector/
├── phishing_detector.py
├── README.md
└── urls.txt (optional input file)
 Future Improvements
Integrate with machine learning models for smarter detection
Author
Joshika Passionate about secure tools, backend systems, and real-world applications.
Build a GUI front-end using Tkinter or Swing

Add real-time URL scanning via browser extension
