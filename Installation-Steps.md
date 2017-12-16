## Mac

* open terminal
* git clone https://github.com/sxsx1xsxs/Time2Meeting.git
* cd ..
* mkdir time2meeting_prject
* mv Time2Meeting/ time2meeting_project/
* cd time2meeting_project/
* virtualenv --python=python3 env
* source env/bin/activate
* cd Time2Meeting/
* pip install -r requirements.txt
* export EMAIL_HOST_PASSWORD='your password'
* export EMAIL_HOST_USER='your_user_name@gmail.com'
* python manage.py makemigrations
* python manage.py migrate
* python manage.py runserver

Now the development server is at http://127.0.0.1:8000/
You can access it via your browser

## Windows user
* similar commands with windows specific way of doing the same thing