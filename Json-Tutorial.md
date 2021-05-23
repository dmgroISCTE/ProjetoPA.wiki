## Tutorial simples sobre Json e funcionalidades do projeto

Existem quatro classes neste projeto: JsonElements, GUI, Actions e Injector.

1. **JsonElements**: permite instanciar objectos do tipo JsonObject, JsonArray, JsonString, JsonBoolean e JsonNumber, através de tipos primitivos, mapas, colecções ou data classes. Os mesmos podem ser instanciados da seguinte maneira: **Exemplo: "** val name = JsonValue("Nome", convertTo("Tiago")) **"**.
Adicionalmente, ainda se encontram presentes duas funções baseadas no padrão de desenho Visitor que, uma devolve todas as strings num determinado Json e outra que procura um objecto conforme os parametros de entrada.

2. **GUI**: é disponibilizada uma interface gráfica para visualização do Json ...


