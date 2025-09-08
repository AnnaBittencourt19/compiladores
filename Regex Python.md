- Match: Significa que o padrão definido no regex foi encontrado
- re.search(): Retorna um Match object, se existe ao menos uma vez o que está sendo buscado, se existe mais de um match apenas o primeiro será retornado, caso não tenha nenhum será "none"
	- .span(): Retorna a posição inicial e a final de um match
	- .group(): Retorna o texto encontrado
 
- re.findall(): Retorna uma lista contendo todos os padrões identificados
	- len(x): pega o tamanho da lista 
- re.split(): Retorna uma lista onde a String pode ser quebrada, ex: se colocar ; ira quebrar(pular linha sempre que aparecer 2 pontos)
- Importar a biblioteca no Python:
```python
import re
```


| Função   | o que retorna                                                            | Quando usar                                                                        |
| -------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- |
| findall  | Matches encontrados                                                      | Quando não precisa de posição ou detalhes, apenas dos matchs(lista)                |
| finditer | Um iterador (significa que precisa usar um for para percorrer) de matchs | Quando precisa de detalhes como texto, posição...                                  |
| search   | Apenas o primeiros match                                                 | Quando precisa apenas saber se existe o match ou se precisa da primeira ocorrencia |

# Exemplos hiper simples

1. Retornar uma LISTA (findall) contendo cada ocorrência de "oi" dentro de um texto:
```python
import re

txt = "oi! teu pai tem boi? Foi o que pensei." 

x = re.findall("oi", txt)
print(x)
print(len(x))

# →Explicação:
	# txt é a variavel que o texto está guardado e que vamos chamar no findall 
	# x é onde vamos armazenar a resposta do findall, nesse caso será "oi oi oi" pois oi aparece 3 vezes no trecho
	# len(x) retona quantas vezes foi encontrado match(quantidade de matches)
```

2. Retornar UM match object (search) se a String rato for encontrada 
```python
import re

txt = "O rato roeu a roupa do rei de roma.Que rato danado!"

x = re.search("rato", txt)

if x:
	print ("Match encontrado!")
else:
	print ("sem match")
	
# →Explicação:
	#search procura o primeiro/um match, usamos o if pra dizer se tem match ou não

```

3. Retornar a POSIÇÃO  inicial e final de um match(SPAN)
```python
import re

txt = "O rato roeu a roupa do rei de roma. Que rato danado!"

x = re.search("r[a-z]+o", txt)

print(x.span())

# →Explicação:
	#o search procura o match (palavra que começa com r e termina com o)
	#o span mostra a posição incial e a final do match

```

4. Retornar a posição inicial e final de todos os matches
```python
import re

txt = "O rato roeu a roupa do rei de roma. Que rato danado!"

for match in re.finditer("r[a-z]+o", txt):
	print(match.span())

# →Explicação:
	#o finditer cria um iterador com os matchs (para percorrer com o loop for)
	# for match in re.finditer significa: para cada match (cada item que o re.finditer retornar) fazer tal coisa. Para cada item do iterador
```

# Exercícios para estudo

##### TEXTO BASE:
```txt
Estudar é transformar conhecimento em poder, e cada desafio nos torna mais fortes. 
Com dedicação e prática, alcançamos resultados incríveis. 
A persistência é a chave da superação.
```

1. Crie um código que verifique se a palavra `"poder"` aparece no texto e retorne se houve match ou não e sua posição inicial.
```python
import re

txt = "Estudar é transformar conhecimento em poder, e cada desafio nos torna mais fortes. Com dedicação e prática, alcançamos resultados incríveis. A persistência é a chave da superação."

x = re.search("poder", txt)

if x:
    print("Palavra encontrada na posição:", x.start())
else:
    print("Não encontrada")
    
# →Explicação: 
	#Search junto com o if verifica se a palavra aparece ou não no texto
#x.start(): retorna a posiçao inicial

```

2. Escreva um código que retorne todas as palavras do texto que terminem com "ão"
```python

import re

txt = "Estudar é transformar conhecimento em poder, e cada desafio nos torna mais fortes. Com dedicação e prática, alcançamos resultados incríveis. A persistência é a chave da superação."

for match in re.finditer("[a-zA-ZéÉáÁíÍóÓúÚçÇ]+ão",txt):
    print(match.group())

# →Explicação: 
	#[a-zA-ZéÉáÁíÍóÓúÚçÇ] isso pega tudo quanto é tipo de letra, com pontuação maiuscula, minucula...
```

3. Com um único regex, substitua as palavras `"fortes"` e `"incríveis"` pela palavra `"gigantes"` e mostre o texto atualizado.
```python
import re

txt = "Estudar é transformar conhecimento em poder, e cada desafio nos torna mais fortes. Com dedicação e prática, alcançamos resultados incríveis. A persistência é a chave da superação."

x = re.sub("(fortes|incríveis)", "gigantes", txt)
print(x)
    
# →Explicação: 
	#o x será um novo texto com as palavras substituidas 
	#Para alterar as duas palavras usasse: (fortes|incréveis) para localizalas 

```

4. Encontre a posição inicial e final da palavra `"dedicação"` dentro do texto.
```python
import re

txt = "Estudar é transformar conhecimento em poder, e cada desafio nos torna mais fortes. Com dedicação e prática, alcançamos resultados incríveis. A persistência é a chave da superação."

x = re.search("dedicação", txt)
if x:
    print("Posição inicial:", x.start())
    print("Posição final:", x.end())
    
# →Explicação: 
    #Search usa if (search nn tem iterador)
    #finditer usa for (finditer tem iterador)



    

```

5. Liste todas as palavras do texto que possuam 8 letras ou mais.
```python
import re

txt = "Estudar é transformar conhecimento em poder, e cada desafio nos torna mais fortes. Com dedicação e prática, alcançamos resultados incríveis. A persistência é a chave da superação."

for match in re.finditer("[a-zA-ZéÉáÁíÍóÓúÚçÇ]{8,}", txt):
    print(match.group())

# →Explicação: 
    #{8,} = no minimo 8 letras

```

6. Divida o texto em partes sempre que encontrar os caracteres "." (ponto) ou "," (vírgula).
```python
import re

txt = "Estudar é transformar conhecimento em poder, e cada desafio nos torna mais fortes. Com dedicação e prática, alcançamos resultados incríveis. A persistência é a chave da superação."

x = re.split("[.,]", txt)

print(x)

# →Explicação: 
    #[] significa um desses, ou ponto ou virgula

```

7. Retorne todas as palavras do texto que contenham a letra "é" (maiúscula ou minúscula). 
```python
import re

txt = "Estudar é transformar conhecimento em poder, e cada desafio nos torna mais fortes. Com dedicação e prática, alcançamos resultados incríveis. A persistência é a chave da superação."

x = re.findall("[éÉ]+", txt)
print(x)


# →Explicação: 
    #[éÉ] significa tanto é minusculo quanto maiusculo
    #findall é mais apropriado para esse caso do que o finditer
```

8. Escreva um código que conte quantas palavras o texto possui.
```python
import re

txt = "Estudar é transformar conhecimento em poder, e cada desafio nos torna mais fortes. Com dedicação e prática, alcançamos resultados incríveis. A persistência é a chave da superação."

palavras = re.findall("[a-zA-ZáéíóúÁÉÍÓÚãõçÇ]+", txt)
print("Quantidade de palavras:", len(palavras))

#→Explicação: 
	#Em regex uma palavra é definida por: [a-zA-ZáéíóúÁÉÍÓÚãõçÇ]+
	#len: Quantidade 

```
9. Usando finditer, percorra todas as palavras que começam com a letra "c" e exiba o texto encontrado junto com sua posição inicial e final.
```python
import re 

txt = "Estudar é transformar conhecimento em poder, e cada desafio nos torna mais fortes. Com dedicação e prática, alcançamos resultados incríveis. A persistência é a chave da superação."

for match in re.finditer(r"\b[cC][a-zA-ZáéíóúÁÉÍÓÚãõçÇ]", txt):

	print(match.group())

#→Explicação: 
	#r"\b significa olhar palavras
	# ^ e $ olham o todo e não palavra por palavra(ínicio)
```