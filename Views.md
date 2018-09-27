# Criando uma view simples

No arquivo my_app/views.py, uma view pode ser criada apenas importando o módulo HttpResponse

		from django.http import HttpResponse
		def index(request):
			return HttpResponse("Olá mundo!")

* Toda view no Django possui um parâmetro obrigatório: request
* HttpResponse retorna apenas texto puro
* existe outra forma de exibir uma view, utilizando a função render() do Django
