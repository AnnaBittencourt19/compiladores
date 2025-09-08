Coisas que analisamos em uma linguagem:
- Legibilidade: Conseguir entender oq o código faz só de ler ele, Python possui boa legibilidade. Entender o que o código faz, a estrutura do código. GOTO's 
- Redigibilidade: Facilidade para escrever o programa, abstração (Classes), simplicidade (Python só escrever o nome da variavel não o tipo)
- Confiabilidade: Um programa que é confiavel se ele se comporta de acordo com o objetivo, tratamento de excessões e verificação de tipos. 
- Eficiência: Tempo de execução de um programa, executa mais rápido (aplicações em tempo real), Python é muito lenta (baixa eficiência)
- Ortogonalidade: Conseguir usar vetor na função, combinar coisas que a linguagem oferecem sem causar erros.
- Reusabilidade: Um código que roda em todas as arquiteturas, linguagens que criam bibliotecas, API'S. Java funciona em qualquer lugar. (funciona em Windows 10, xp, 11, etc.)
- Modificabilidade: Facilidade de alterar o programa sem implicações em outras partes do mesmo.  
- Portabilidade: Roda em tablet, smartphone, computador, implementação híbrida. Java roda em uma máquina virtual (JVM). 

Paradigmas: 
- Imperativo: Por ordem, faz oq você mandar, lista de instruções
  - 
Declarativo vc nn

Logico: Da IA, cria rede de conhecimento
- If: Keyword
- Lexico: : Ler termos
	- Varredura lê o código (varredura), termos não categorizados: Lexemas. Faz analise lexica manualmente na prova
	- é antes da analise sintática. vê o que existe na linguagem (só vê se faz parte da linguagem, if e símbolos fazem parte). Separação do tokens antes da analise sintática: Analise lexica
	- Lexema ()
	- 
Atividade: tokens, padrões e lexemas:
```
%% código java:  %%
if(i==j){ // vamos colocar o if para buscar ele, o if é uma palavra-chave(kw), (parentese) é um separador
	z=0;
}
}

```
Em tokens: (tabela hash?? tabela simbols onde armazena estudar isso tabela hash)
<if, kw> if é uma keyword(kw)
<(, sp> abrir parênteses é uma separação (sp)
<i, id> o i é um identificador (nome de variável)
<== ,op> == é um operador
<j, id>
<), sp>
<{, sp>
<z, id>
<=, op>
<0, lt> 0 é um literal, um valor(int, string, algo declarado/valor é um literal)
<; , sp>
<}, sp>
<else, kw>
Não faz categorização de coisas iguais, ex: z, {, ; que já foram feitos
<1, lt>
Na prova: categorizar, quantos tokens o programa retorna (cuidado para não repetir)


```
%% código em c++: %%
while(x1 != 3){
	printf("Valor de X:%d", x1);
	x1 = x1+1;
}

```
em tokens: (em java) ler em java no site 
<while, kw>
<(, sp>
<x1, id>
<!= , op> 
<3, lt>
<), sp>
<{, sp>
<printf, id> // nn existe em java então é uma função que não existe em java, estamos falando de java não de c++
<"Valor de X:%d", lt>
<, , sp>
<;, sp>
<=, op>
<+, op>
<1,lt>
<}, sp>

```
%% código python %%
num = float(input("Entre com um num:))
while num > 0:
	num = 0.5
print(num)

```
<num, id>
<=, OP>
<float, KW> 
<(, SP>
<input, ID>
<"Entre com um num: ", LT>
<), SP>
<while, KW> 
< > , OP>
<0, lt> 
