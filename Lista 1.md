 1. O que são os paradigmas das linguagens de programação e como são classificados? Explique.
	 - Um paradigma é um conjunto de características que servem para categorizar um grupo de linguagens. Podendo ser Imperativo (Estruturado, Orientado a Objetos ou concorrente) ou declarativo (funcional ou lógico). Ou seja, são grupos de tipos de linguagens, se uma linguagem é orientada a objeto ela é classificada como imperativa. (ex: Java).

2. Quanto às gerações das Linguagens de Programação como elas podem ser classificadas? Cite um exemplo de linguagem pertencente a cada uma delas.
	 - Existem 5 gerações das linguagens de programação. A primeira geração são as linguagens que utilizam a linguagem das máquinas (linguagem binária 0 e 1). A de segunda geração são linguagens de montagem (mais utilizadas em hardware, elas são a ponte entre a linguagem de alto nível e a de baixo nível). Ex: Assembly. As de terceira geração são de alto nível, elas são melhores lidas pelos seres humanos e seguem uma sequência lógica. Ex: Python. As linguagens de quarta geração são consideradas linguagens de altíssimo nível, elas permitem que o programador especifique o que o computador deve fazer sem precisar dizer como ele deve fazer. Exemplo: SQL.Já as de quinta geração são as mais inteligentes e são baseadas em lógicas matemáticas.
3. O que são tradutores de linguagens de programação? Quais os tipos mais populares e suas principais diferenças?
	 - Existem dois tipos de tradutores (compiladores e interpretadores). A principal diferença entre eles é que o compilador traduz o código INTEIRO para a linguagem da máquina antes de executar e a o interpretador traduz linha a linha e não executa tudo de uma vez.

4. O que são bibliotecas (libraries ou libs)? Todas elas podem ser facilmente adicionadas ou removidas pelos desenvolvedores em seus códigos? Explique.
	 - As bibliotecas são arquivos auxiliares que possuem diversas funções específicas. (são funcionalidades prontas para serem usadas) Elas podem ser estáticas (são inseridas antes de utilizar o compilador) ou dinâmicas (são inseridas em uma das fases do compilador). Elas podem ser adicionadas ou removidas pelo programador, porém a remoção pode afetar a funcionalidade do projeto.

5. Que estratégias podem ser usadas pelos compiladores ao detectarem possíveis erros durante o processo de compilação? Explique.
	 - Abortar que é parar a compilação em qualquer uma das fases caso encontre erro ou recuperar que é tentar continuar o processo, desconsiderando o erro.

6. Em um processo de compilação, quais são as fases geralmente envolvidas? Explique sucintamente o papel de cada uma delas.
	- Análise léxica, leitura ou Scanning: Lê um programa e o quebra em pedaços(Produz tokens). 
	- Análise Sintática: Utiliza os tokens para checar a ordem. int a = 5; Fica assim em tokens: [TIPO: int\] [VARIÁVEL: a\] [=\] [VALOR: 5\] [;\]
	- Semântica (sentido): Verifica se o que foi escrito faz sentido para a linguagem (ex: verificação de tipo). Realiza o processo de coerção (conversão automática de um tipo de dado para outro tipo).
	- Geração de código fonte intermediário: Deve ser facilmente produzida e ser facilmente traduzida para a máquina alvo. (É quando o compilador traduz o código para uma representação intermediária que fica entre o código original (ex:C) e o código da máquina (binário)).
	- Otimização: Transformações no código intermediário com o objetivo de produzir um código melhor, mais rápido e que consuma menos energia. (inibe coisas não relevantes).
	- Geração de código alvo: Transforma o código em código de máquina (binário). Passa o programa para linguagem Assembly.
7. O que você entende por compilação cruzada? Dê exemplos de dispositivos que podem/devem utilizar desta técnica para executar seus programas. 
	 - Compilação cruzada é quando você escreve e compila um programa em um computador (Host/dono da casa) para rodar em outro dispositivo (target/alvo) com outro tipo de processador, gera o código para outro tipo de processador (Usamos compilador cruzado quando o dispositivo alvo não tem compilador, não tem poder, etc). Um exemplo é programar um código em um notebook com windows (processador x86) e o código rodar em um Raspberry Pi (processador ARM).

8. O que você entende por compiladores híbridos e qual o diferencial desta abordagem? Explique.
	 - Um compilador híbrido é um sistema que compila parte do código-fonte para um formato intermediário, como bytecode (um código mais próximo da linguagem de máquina, mas ainda não específico de nenhum hardware, usado como ponte entre o código-fonte e a execução final), e depois interpreta ou compila esse bytecode em tempo de execução (ou seja, enquanto o programa está sendo executado no computador, e não antes disso), geralmente com o uso de uma máquina virtual (VM). O Bytecode não é diretamente executado pelo computador e sim pela VM. Bytecode: Um código mais simples e padronizado, independente do sistema operacional.

9. Além do processo de tradução de linguagens de programação, cite duas outras áreas que a teoria de compiladores pode ser utilizada para resolver problemas computacionais.
	 - A análise de código para detectar erros ou ameaças: A teoria de compiladores ajuda a criar ferramentas que leem o código de um programa e identificam erros ou possíveis falhas de segurança, antes mesmo de o programa ser executado.
	 - Otimização de programas: Ela também ajuda a melhorar o desempenho de programas, reorganizando o código para que ele rode mais rápido ou use menos memória, sem mudar o que ele faz.

10. Existe a linguagem de programação perfeita? Para ajudar a responder esta pergunta, analise as propriedades desejadas das linguagens de programação e dê sua opinião.
	 - Não existe uma linguagem de programação perfeita porque cada uma tem pontos fortes e fracos. Algumas são mais fáceis de aprender, outras são mais rápidas, algumas funcionam melhor para aplicativos, outras para sites ou inteligência artificial. O que é bom para um projeto pode não ser para outro. Então, a melhor linguagem depende do que você precisa fazer. Se existisse uma linguagem perfeita, ela seria fácil, rápida, segura e funcionaria em qualquer lugar, mas nenhuma conseguiu juntar tudo isso ainda.
