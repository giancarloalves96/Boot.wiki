Welcome to the Boot wiki!

Neste programa, o objetivo final é, essencialmente, um bloco de anotações mais completo, com controle de quais notas foram criadas, quando, e o seu assunto.

Foram cinco classes implementadas, que serão descritas a seguir:
- Note: classe que representa uma nota, com propriedades de nome, tags, texto e data, e métodos referentes a esses campos.
- Notepad: classe que herda de JFrame, ou seja, representa uma janela no programa. Ela é a responsável pela escrita do texto das notas, seja para edição, seja para criação.
- Filters: classe que herda de JFrame, ou seja, representa uma janela no programa. Ela é a responsável pela definição do nome e das tags de cada nota, seja para edição, seja para criação.
- Initial: classe que herda de JFrame, ou seja, representa uma janela no programa. Ela é a principal janela do programa, e é responsável pela interação do usuário com as notas existentes e pela criação de novas notas. Fornece opções de ordenar as notas por nome e data, filtrar as notas por tags ou nome, editar nome e tags das notas, criar uma nova nota ou editar uma nota existente. Ela chama as classes Filters e Notepad para realizar as tarefas referentes a edição e criação de notas, passando um objeto Note (por referência, já que não é tipo fundamental) e capturando os eventos de fechamento das janelas de edição, de modo a atualizar o banco de notas.
- Main: classe simples, que cria uma nova tela Initial para o programa.

Dentro de poucas horas o vídeo estará disponível!