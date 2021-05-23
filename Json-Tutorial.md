## Tutorial simples sobre Json e funcionalidades do projeto

Existem quatro ficheiros principais neste projeto: JsonElements, GUI, Actions e Injector.

1. **JsonElements**: permite instanciar objectos do tipo JsonObject, JsonArray, JsonString, JsonBoolean e JsonNumber, através de tipos primitivos, mapas, colecções ou data classes. Os mesmos podem ser instanciados da seguinte maneira:
 **Exemplo: "** val name = JsonValue("Nome", convertTo("Tiago")) **"**. 
Adicionalmente, ainda se encontram presentes duas funções baseadas no padrão de desenho Visitor que, uma devolve todas as strings num determinado Json e outra que procura um objecto conforme os parametros de entrada.

2. **GUI**: é disponibilizada uma interface gráfica que contem informação sobre a árvore que é criada com base numa estrutura visitor de json, dá display de toda a data dentro de cada nó da árvore e possui ainda um mecanismo de pesquisa através de um text field.

3. **Injector**: classe que tem como função fazer com que os plugins sejam implementados na interface gráfica através de um ficheiro extra que contem a informação sobre que plugins mostrar.

4. **Actions**: contém todo o codigo dos plugins e estes estão distribuídos da seguinte maneira:

* DefaultView - Mostra interface inicial sem qualquer plugin de imagem;
* ImageView - Melhora a interface esteticamente adicionando imagens a cada nó dependendo do que cada um representa, modifica o titulo de cada nó conforme o seu conteúdo e ainda exclui todos os nós considerados como booleanos (algo que pode ser mudado apenas alterando o tipo de objecto que quer excluir da apresentação da árvore);
* EditProp - Permite editar o nome de um determinado nó do Json;
* WriteToFile - Escreve a informação selecionada na árvore para um ficheiro de texto;
* ValidateNames - Verifica se todos os nós têm nome. Caso encontre algum nulo ou definido como "" retornará que é inválido.
* Visualization - Abre uma janela extra que permite visualizar o objecto selecionado de uma forma alternativa.






