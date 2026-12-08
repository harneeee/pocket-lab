# pocket-lab
Pocket Lab - Virtual Laboratory for Students

Pocket Lab lets students perform lab practicals virtually, so they can learn and build confidence without needing physical lab equipment.

Features
Virtual experiments with step-by-step instructions
Interactive simulations
Result visualization
Student progress dashboard
No physical lab equipment needed
Tech Stack
Area	Tools
Language	Python
Backend	FastAPI
Database	SQLite, SQLAlchemy
Environment	Google Colab
Public access	ngrok
How It Works
The student opens Pocket Lab and selects an experiment.
The app shows step-by-step instructions to perform it virtually.
The student runs the experiment and sees the results visualized.
Progress is saved and shown on the student dashboard.
Getting Started
Run on Google Colab
Open the notebook in Google Colab.
Install the dependencies:
bash
pip install fastapi uvicorn sqlalchemy pyngrok nest_asyncio
Add your ngrok auth token in the notebook (use Colab Secrets, do not paste it into the code).
Run all cells. The app starts and ngrok prints a public URL.
Open the URL in your browser.
Run locally
bash
git clone <your-repo-link>
cd pocket-lab
pip install -r requirements.txt
uvicorn main:app --reload

Then open http://127.0.0.1:8000.

Project Structure
pocket-lab/
├── main.py            # FastAPI app and routes
├── models.py          # SQLAlchemy models
├── database.py        # SQLite connection
├── requirements.txt
└── README.md

Update the file names above to match your repo.

Future Improvements
Add more experiments and subjects
Add user login for students and teachers
Deploy on a permanent hosting service
