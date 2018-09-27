# Criar um projeto Django
	
		$ django-admin startproject my_project
* troque my_project pelo nome do seu projeto

1. Para executar, entre na pasta onde o projeto Django foi criado e execute:
	
		$ python manage.py runserver

Em seguida, acesse no navegador: 

http://127.0.0.1:8000 ou http://localhost:8000
	
Opcionalmente, você pode substituir pelo IP da sua máquina, fazendo com que seu aplicativo possa ser acessado por outras máquinas

	$ python manage.py runserver http://<seu_endereco_ip>:5555
