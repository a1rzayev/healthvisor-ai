# healthvisor-ai
ML ai app on python to determine medical problems for patients

## Setup Instructions

1. **Clone the repository** (if you haven't already):
   ```bash
   git clone <repo-url>
   cd healthvisor-ai
   ```

2. **Create a virtual environment:**
   ```bash
   python3 -m venv venv
   ```

3. **Activate the virtual environment:**
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```
   - On Windows:
     ```cmd
     venv\Scripts\activate
     ```

4. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

5. **Run the application** (example for FastAPI with uvicorn):
   ```bash
   uvicorn main:app --reload
   ```
   *(Replace `main:app` with your actual entrypoint if different)*
