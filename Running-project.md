
### Running project
1. Clonning project ```git clone https://github.com/mateusz800/blog```
2. ``` cd ``` into project folder
4. Creating virtual environment ```python -m venv venv```
5. Activating venv ```source venv/bin/activate```
6. Installing dependencies ``` pip install -r requirements.txt ```
7. Changing settings.py (email server credentials)
3. Migrating the database ```python manage.py migrate```
4. Starting server ```python manage.py runserver```

The application will run on ```127.0.0.1:80000```


Steps that you have to follow if you want to edit frontend
1. cd frontend
2. yarn install
3. npm run dev
