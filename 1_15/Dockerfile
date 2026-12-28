FROM python

EXPOSE 8000

WORKDIR /usr/src/app

RUN apt-get update

RUN apt-get install -y curl

RUN curl -L https://github.com/Joacim-S/CyberSecProject/archive/refs/heads/main.tar.gz | tar -xz

WORKDIR /usr/src/app/CyberSecProject-main/mysite

RUN pip install -r requirements.txt

RUN python3 manage.py migrate

CMD ["python3", "manage.py", "runserver", "0.0.0.0:8000"]
