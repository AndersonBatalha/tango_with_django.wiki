# Gerenciar as dependências do projeto

1. Listar todas as dependências instaladas
	
			$ pip freeze

2. Após instalar todos os pacotes necessários, é possível gerar um arquivo com as dependências instaladas.
	
			$ pip freeze > requirements.txt

3. Caso seja necessário reinstalar esses pacotes em outra máquina, basta executar:
	
			$ pip install -r requirements.txt

#  Verificar as versões instaladas
1. Python
	
			$ python --version

2. Django
	
			$ python -c ‘import django; print (django.get_version())’
