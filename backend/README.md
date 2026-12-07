### Run the backend locally

```bash
cd backend
python3 -m venv env
source env/bin/activate        # Windows: env\Scriptsctivate
pip install -r requirements.txt
python3 manage.py migrate
python3 manage.py runserver
```
