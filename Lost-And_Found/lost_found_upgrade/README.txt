LOST & FOUND UPGRADE - LOCAL SETUP

1. Back up your current project folder and items.db first.
2. Replace app.py and the templates folder with the files in this package.
3. In your project terminal run:
   pip install -r requirements.txt
4. Optional: set a persistent secret key before running (PowerShell):
   $env:FLASK_SECRET_KEY = "put-a-long-random-secret-here"
5. Run:
   python app.py
6. Open http://127.0.0.1:5000

Notes:
- Existing items.db should remain in the project root. Back it up before testing.
- Phone/email are stored but are not shown on public browse pages.
- Delete PINs are hashed, not stored as plain text.
- This version does not yet include account signup/login, Gemini API, QR code, or live tracking.
- Keep debug mode off for deployment. COOKIE_SECURE=1 should only be used behind HTTPS.

GEMINI AI CHAT
- Install dependencies: pip install -r requirements.txt
- Create a Gemini API key in Google AI Studio: https://aistudio.google.com/app/apikey
- PowerShell (same terminal before starting Flask):
  $env:GEMINI_API_KEY = "YOUR_API_KEY"
  $env:FLASK_SECRET_KEY = "a-long-random-secret"
  python app.py
- Open http://127.0.0.1:5000/assistant
- The AI chat uses Google Search grounding; nearby recommendations require the user to click Share my location and allow browser location access. Google Maps grounding is only sent when coordinates are explicitly shared.
- Never put the API key in HTML, JavaScript, or a public repository.
