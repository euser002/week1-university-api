API support these endpoints:

GET / returns a welcome page with API information.
GET /students returns all students.
GET /students/{student_id} returns one student by ID.
If the student does not exist, return a 404 JSON error.

Have to make sure:

Your virtual environment works.
Your requirements.txt contains fastapi and uvicorn.

Create a new folder called:
week1-university-api
Open it in VS Code.

Open a VS Code terminal.

Create and activate a virtual environment.

On macOS/Linux:

python3 -m venv .venv
source .venv/bin/activate
On Windows PowerShell:

python -m venv .venv
.venv\Scripts\Activate.ps1

Create a requirements.txt file with:
fastapi==0.141.1
uvicorn==0.52.4

Install the requirements:
python -m pip install -r requirements.txt

Run by using uvicorn

uvicorn main:app --reload

And then access the local machine via port 8000 as follow

http://127.0.0.1:8000/
http://127.0.0.1:8000/students/
http://127.0.0.1:8000/students/s1
http://127.0.0.1:8000/students/s10