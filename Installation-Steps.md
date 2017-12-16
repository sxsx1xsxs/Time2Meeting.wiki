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
* python manage.py makemigrations
* python manage.py migrate
* python manage.py runserver