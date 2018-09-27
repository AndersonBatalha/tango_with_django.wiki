# Criar o ambiente virtual

1.  Instalar o pacote virtualenv
	
		$ sudo apt-get install virtualenv virtualenvwrapper

2. Na pasta do projeto, criar o ambiente virtual
	 
		$ mkvirtualenv -p `which python3` my_env

3. Ativar / desativar o ambiente virtual
	
		$ source env/bin/activate
		$ deactivate
	
4. Principais comandos
		
	1. Criar um novo ambiente
			
			$ mkvirtualenv -p `which python` my_env
					   
	2. Listar os ambientes criados
			
			$ lsvirtualenv

	3. Remover
			
			$ rmvirtualenv my_env

	4. Mostrar detalhes do ambiente virtual
			
			$ showvirtualenv env2

	5. Alternar entre ambientes
			
			(env) $ workon env2
