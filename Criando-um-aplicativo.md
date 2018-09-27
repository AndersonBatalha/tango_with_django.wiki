1. Na mesma pasta onde foi criado o projeto Django deve ser criado o aplicativo.

			$ python manage.py startapp my_app
		
 * troque my_app pelo nome do seu aplicativo

2. Inclua o aplicativo criado no arquivo de configuração my_project/settings.py
Onde se encontra "INSTALLED_APPS", inserir ao fim da lista:
	
			INSTALLED_APPS = [
				(...)
				'my_app',
			]

3. Opcional: ainda no arquivo settings.py, é possível alterar o fuso horário e idioma
	
			LANGUAGE_CODE = 'pt-br'
			TIME_ZONE = 'America/Sao_Paulo'
