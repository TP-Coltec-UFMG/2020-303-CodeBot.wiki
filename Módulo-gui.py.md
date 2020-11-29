# O módulo gui.py

O módulo de GUIs que criamos para o nosso jogo consiste em:

* [[Um parser de XML.|Módulo-gui.py#o-parser-de-xml]]
* [[Uma estrutura de dados árvore.|Módulo-gui.py#o-gerador-da-árvore]]
* [[Elementos desenháveis.|Módulo-gui.py#a-herança-de-elementos]]

***
## O parser de XML:

Nós importamos a biblioteca `html.parser` para realizar todo o trabalho. Como o nome diz, ela é especializada em arquivos HTML, porém também suporta a sintaxe XHTML, que é baseada no XML.

A maneira como ela funciona é simples: precisamos criar uma classe que extende/herda a classe `html.parser.HTMLParser`, e implementa alguns de seus métodos.

Os [métodos que implementamos](https://github.com/TP-Coltec-UFMG/codebot/blob/9a349cecb8e0c90d45ac41bae8cc87f6c81c0f83/src/gui.py#L413) são:

```py
class LoaderXML(html.parser.HTMLParser):
    # Handlers
    def handle_starttag(self, tag, attrs):
        # Code...
        pass

    def handle_endtag(self, tag):
        # Code...
        pass

    def handle_startendtag(self, tag, attrs):
        # Code...
        pass

    def handle_data(self, data):
        # Code...
        pass
```

Cada um desses métodos são _handlers_, ou seja, métodos que gerenciam algum "evento" no código. Para iniciar o _parser_, devemos instanciar a classe e chamar o seu método `feed`. Exemplo:

```py
with open("path/to/document.xml") as file:
    text = file.read()
    xml = LoaderXML()
    xml.feed(text)
```

Isso passará o controle para o método `feed()`, que por sua vez irá chamar ocasionalmente os nossos handlers para lidar com o processo de parsing. Essa rotina não acontece de modo assíncrono, por isso não são verdadeiros eventos.

Cada vez que a função `feed()` encontrar alguma tag no código que passamos, ela irá chamar o nosso método `handle_starttag(self, tag, attrs)` com os parâmetros de acordo, por exemplo. Isso significa que:

* [x] A função é bem flexível, portanto podemos usá-la para documentos XML ao invés de apenas HTML/XHTML, e definir os nossos próprios elementos.
* [ ] Temos que lidar com a construção da estrutura de dados nós mesmos.

Existem várias maneiras de resolvermos este problema. Podemos salvar todas as chamadas (salvar os parâmentros em algum objeto) aos _handlers_ em uma fila e depois iterar sobre os seus elementos, ou podemos usar alguma pilha separada juntamente com a própria árvore a ser construída. De ambas as maneiras, precisaríamos de alguma estrutura de dados auxiliar para fazer esse processo.

Foi aí que pensamos na possibilidade de utilizarmos _generators_ recursivos para construir a árvore diretamente, com todo o estado desse procedimento salvo na pilha interna do próprio gerador. Seguem mais informações no próximo tópico desta página.

***
**Leia mais:**
* [html.parser — Simple HTML and XHTML parser](https://docs.python.org/3/library/html.parser.html#module-html.parser)
***
## O gerador da árvore:

Para salvar todos os elementos que o parser analisava de maneira efetiva e fácil, decidimos usar os geradores do Python como corrotinas.

Para criarmos um gerador, devemos usar a palavra `yield`:

```py
def fibonacci():
    a, b = 0, 1
    while True:
        a, b = b, a + b
        yield a

for f in fibonacci():
    print(f)
```

Isso criará um objeto iterável que produz todos os números fibonacci, infinitamente. Quando a função alcança a linha do `yield`, ela "retorna" o valor dado sem terminar a função, mas sim pausando o seu estado para posteriormente retomar a execução de onde parou.

`yield` também pode ser parte de uma expressão, de tal modo que retornará o valor passado **de volta à função** pelo seu método `.send()`. A função abaixo exemplifica como é possível mandar e receber valores do gerador (nas duas direções) ao mesmo tempo: 

```py
def create_generator():
    while True:
        # A linha seguinte "produz" a string e espera o próximo valor de send():
        x = yield "String produzida!"
        print("No gerador: " + x)

# A função a seguir simplesmente retorna o objeto de gerador, sem executá-lo:
g = create_generator("Valor inicial")
# Precisamos chamar next() para iniciar o gerador (executa até dar o primeiro yield):
next(g)

for i in range(10):
    # As seguintes chamadas à send() irão enviar a string e esperar o próximo valor de yield:
    x = g.send("String enviada!")
    print("Na main: " + x)
```

Usando isso, conseguimos implementar uma corrotina que, cada vez que ela recebe um valor de um handler pelo seu método `send()`, executa uma parte de seu código e voluntariamente devolve a execução ao método feed() do parser. Essa parte do código seria inicializar/finalizar algum elemento, e o adicionar na estrutura de dados que queremos construir.

Além disso, é possível definir uma corrotina recursiva com a linha `yield from`. Este comando basicamente recebe um outro gerador, e recebe/envia valores a ele direto da função principal. Exemplo:

```py
level = [
    "    repeat 1",
    "  repeat 2:",
    "repeat 3:",
]

def generator(a):
    if a == 0:
        return
    for i in range(a):
        yield level[a - 1]
        yield from generator(a - 1)

for v in generator(3):
    print(v)
```

A função acima repete cada nível _a_ vezes, e chama a si mesma recursivamente para o nível abaixo. O resultado seria:

```
repeat 3:
  repeat 2:
    repeat 1
  repeat 2:
    repeat 1
repeat 3:
  repeat 2:
    repeat 1
  repeat 2:
    repeat 1
repeat 3:
  repeat 2:
    repeat 1
  repeat 2:
    repeat 1
```

Com todos esses conhecimentos, fizemos este [método](https://github.com/TP-Coltec-UFMG/codebot/blob/9a349cecb8e0c90d45ac41bae8cc87f6c81c0f83/src/gui.py#L347). A cada `yield` ele recebe um objeto `HandlerArgs` e processa o elemento de acordo, adicionando-o à árvore. Ele também é capaz de se chamar recursivamente para construir a hierarquia completa da estrutura.

***
**Leia mais:**
* [Coroutine in Python](https://www.geeksforgeeks.org/coroutine-in-python/)
* [Generators in Python](https://www.geeksforgeeks.org/generators-in-python/)
* [Can generators be recursive?](https://stackoverflow.com/a/38285533)
* [Syntax for Delegating to a Subgenerator](https://docs.python.org/3/whatsnew/3.3.html#pep-380-syntax-for-delegating-to-a-subgenerator)
***
## A herança de elementos:

Como resultado do gerador, recebemos uma árvore de elementos representando a nossa Graphical User Interface (GUI). Ela consiste em uma hierarquia de objetos de subclasses de `Element`. Cada elementos é formado por uma `tag`, alguns dados (`data`, opcional) e alguns elementos filhos (`children`, opcional). Cada tag também pode receber alguns atributos (`attrs`), que controlam algumas propriedades do elemento.

Os elementos são instanciados com a subclasse correta de acordo com a tag. Cada subclasse implementa alguns métodos que todo elemento precisa ter, como o método de calcular o tamanho mínimo e o método de desenhar.

O método de desenhar recebe um objeto _drawable_ (a tela) e um retângulo indicando a área reservada àquele elemento. Os elementos mais "interessantes" são as subclasses da subclasse `Container` (`Element -> Container -> *`). Eles são os elementos responsáveis por dividir e repartir a região retangular passada a eles, e chamar o método de desenhar de cada um de seus elementos filhos.

Os containers são os elementos principais em alcançar uma tela "responsiva", i.e. que se ajusta de acordo com as dimensões da janela. Escrevi em aspas pois ainda estão longe da perfeição, e por enquanto só aumentam e diminuem o tamanho dos elementos filhos, sem reorganizá-los de maneira muito complicada.

Os atributos das tags controlam várias propriedades dos respectivos elementos, como o comportamento de algum container, o tamanho preferível de algum filho de container, cores e etc. É possível dizer a um container para centralizar seus elementos facilmente, assim como alinhá-los à direita/esquerda, ou até justificá-los (espaçar igualmente pela área disponível).

Com esse sistema poderoso, designar telas da interface fica mais fácil e simples. Exemplo de tela simples:

<img src="https://github.com/TP-Coltec-UFMG/codebot/blob/main/wiki-imgs/img-1.png" alt="Screenshot da janela da aplicação" width="700">
