Joaquim Magalhães da Mota
# ERRO 1 : O timezone não foi importado, assim o codigo não pode acessar, tive que importar do django.utils, assim, permitindo que o código acesse.
# Erro 2 :Com o template/portal o programa não consegue acessar o arquivo index.html, pois não está na ordem correta de caminho.
# ERRO 3: Quando é from models import Professor fica inválido no framework django, que os modelos precisam ser importados desde a raiz.
# ERRO 4: A sintaxe estava invalida, não permitindo que o código rode, tive que importar o include do django.urls para poder corrigir o erro, e assim deixando o código correto.
# ERRO 5: Estando escrito 'especialidade' que não está no models, o programa não consegue acessar o modelo, assim tive que corrigir para 'disciplina que é o modelo correto e existente.
# Erro 6 : O app 'portal' foi adicionado assim sendo permitido que o Django reconheca os atributos do app.
# ERRO 7: Estava errado pois IntergerField não armazena os numeros como String, assim não sendo possivel cadastrar matriculas com zero à esquerda.
# ERRO 8: A view 'cadastro' não existia, assim o programa não conseguia acessar. Para corrigir eu poderia apagar a linha, ou criar.

Descrição do projeto : O sistema escolar django, é um sistema de cadastro, que armazena dados de alunos, professores e de aulas, para que a escola seja mais organizada, moderna e facil de adminstrar. O sistema permite cadastrar e registrar informações específicas de cada Entidade (Professor, aluno ou aula), cada entidade tem suas especificações.

# Como rodar o projeto 
1. Voce precisa criar o ambiente virtual para isso utilize o comando: python -m venv venv 
depois voce precisa ativa-lo, use: .\venv\Scripts\activate
2. Depois voce precisa instalar o django localmente: pip install django
3. Agora, para rodar o servidor: python manage.py runserver
