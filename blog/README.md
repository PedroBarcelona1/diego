Venv para que el proyecto no tuviera conflictos con las dependecias ya instaladas.

Crear el entorno virtual
py -m venv .venv

Esto generó la carpeta .venv con todo el entorno.

Activarlo
.venv\Scripts\activate

Actualizar pip 
py -m pip install --upgrade pip

Instalar Django, Tailwind, y Pillow:

pip install "django==5.2.6" django-tailwind "django-tailwind[reload]" pillow

Migraciones del ORM
py manage.py makemigrations
py manage.py migrate

Ejecutar el servidor local
py manage.py runserver

Con esto ya pude comprobar que todo funcionaba correctamente.

2. requirements.txt 

Para poder replicar el entorno en máquinas distintas:
pip freeze > requirements.txt

Así se generó un archivo con todas las librerías que usó mi entorno.

3. Entornos virtuales 

Crear entorno e instalar dependencias
pipenv install "django==5.2.6" django-tailwind "django-tailwind[reload]" pillow

Entrar al entorno
pipenv shell

Aplicar migraciones
pipenv manage.py makemigrations
pipenv manage.py migrate

Correr el servidor
pipenv manage.py runserver

Exportar requirements
pipenv requirements > requirements.txt

4. Docker Compose 

Configurar Docker Compose para levantar varios servicios a la vez.

Lo que va dentro del command es para que cada vez que el servicio se inicia, primero se apliquen las migraciones de Django y después se arranque el servidor

Restart para que el contenedor se reiniciara automáticamente si fallaba.

5. Despliegue en producción 

Ejecutar Django con Gunicorn

Comando:gunicorn modulo.archivo-config-wsgi:application --bind 0.0.0.0:8000


Problemas que tuve que corregir:

Quitar django-browser-reload 

Eliminarlo de requirements.txt y del proyecto

6. Despliegue producción

Crear un default.conf donde hay que configurar:

/static/ 
/media/ 

7. Configurar STATIC_ROOT

Añadir: 
STATIC_ROOT = BASE_DIR / "staticfiles"

Esto hizo que Django recopile todo en una sola carpeta ejecutando:

python manage.py collectstatic

8. Volúmenes compartidos entre 2 contenedores

Montar un volumen compartido:

Django escribe en /app/staticfiles

Nginx lo lee desde /usr/src/app/staticfiles

Esto permitió que los estáticos generados por Django se sirvieran desde el contenedor web.