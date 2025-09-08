- Âncoras: 
```regex 
	→ ^ é o operador que marca o ínicio. Exemplo: ˆ10 (tem que começar com 10)
	→ $ é o operador que marca o final. Exemplo: 111$ (tem que terminar com 111)
```

- Classes:
```regex
	→ [0-9] significa números de 0 até 9
	→ [ˆ1] significa qualquer caractere que não seja o 1
	→ . significa qualquer caractere
```

- Quantificadores: 
```regex
	→ * significa que pode ter 0 ou mais repetições. Exemplo: [0-9]* pode ser que não tenha nenhum número de 0 a 9 porém pode ter 1 ou vários
	→ + significa que deve haver 1 ou mais repetições. Exemplo: [0-9]+ deve ter pelo menos um número de 0 a 9
	→ {n} significa que deve aparecer/acontecer exatamente n vezes. Exemplo: [0-9]{3} (deve ter exatamente 3 dígitos de 0 a 9)
	→ {m,} significa que deve aparecer m ou mais vezes (no minimo m). Exemplo: 1{2,} (pelo menos 2x o 1)
	→ {m,n} significa no minimo m e no máximo n vezes. Exemplo: [0-9]{0,3} (pode ter 0 vezes, 1 vez, 2 vezes e 3 vezes mas não pode ter mais que isso, o máximo são 3)
```

- Explicando com exemplos:

1. Começa com 10 
```regex
ˆ10[0-9]*$

	→Explicação:
	^ marca como o começo o 10 após significa que o deve 10 estar no começo
	O [0-9]* indica que pode ter nenhum ou vários números de 0 até 9 após o 10
	$ marca o fim
	
	Ou seja, um número que comece em 10 e que pode ou não ter números depois do 0
```

2. Termina com 111 
```regex
ˆ[0-9]*111$

	→Explicação:
	^ começo o que está perto dele está no começo
	[0-9]* Pode ou não ter números de 0 a 9 antes do 111
	111$ termina com 111
```

3. Começa com 1 e termina com 0
```regex
ˆ1[0-9]*0$

	→Explicação: 
	ˆ1 começa com 1
	[0-9]* pode ter nenhum ou vários números entre o 1 e o 0
	0$ termina com 0
```

4. Contém pelo menos três dígitos 1
```regex
ˆ(.*1){3,}.*$

	→Explicação:
	(.*1) significa que pode ter qualquer coisa antes do 1 e também pode não ter
	{3,} deve ter pelo menos 3 recorrencias do 1 
	.* pode ter qualquer número depois do 1, só importa se tem 3
	
	O uso de (.*) .* significa que não importa o que tem antes ou depois do 1 
	
Também poderia ser resolvido da seguinte mandeira (mais recomendado)
ˆ([ˆ1]*1){3,}.*$
	
	→Explicação:
	(...) estar entre parenteses significa que o que está dentro que será submetido a repetir 3x (agrupa situações para aplicar a repetição)
	[ˆ1] significa qualquer digito que não seja o 1
	* nenhuma ou mais vezes 
	([ˆ1]*1) significa que pode ou não ter um número que não seja o 1 antes do número 1 
	{3,} significa que o que está entre parentese antes dele pode ocorrer 3 ou mais vezes
	.* significa que o que vem após não faz diferença	
```

5. Contém o padrão 0101 em qualquer lugar
```regex
0101

	→Explicação: 
	Como não existe nenhuma restrição de tamanho ou local podemos escrever apenas o que estamos buscando, ou seja, se queremos encontrar algo em qualquer lugar e independente do lugar usamos apenas os caracteres que estamos buscando
```

6. Exatamente 3 dígitos 
```regex
ˆ[0-9]{3}$

	→Explicação: 
	[0-9] significa qualquer dígito
	{3} exatamente 3 dígitos
```

7. Pelo menos 3 dígitos
```regex
ˆ[0-9]{3,}$

	→Explicação:
	[0-9] qualquer digito
	{3,} no minimo 3 vezes
```

8. Terceiro digito é 0
```regex
ˆ[0-9]{2}0[0-9]*$

	→Explicação:
	[0-9]{2} qualquer número de 0 até 9 ira se repetir exatamente 2 vezes (2 primeiros digitos)
	0 significa que o 0 vem depois dos 2 digitos anteriores, ou seja, ele é o terceiro digito
	[0-9}* pode ter qualquer número depois em qualquer quantidade 
```

9. No máximo 3 dígitos
```regex 
ˆ[0-9]{0,3}$

	→Explicação: 
	[0-9] qualquer número de 0 até 9
	{0,3} no mínimo 0 e no máximo 3 {minimo, maximo}
```

10. Tamanho múltiplo de 3
```regex
ˆ([0-9]{3})+$
	
	→Explicação:
	[0-9]{3} qualquer número de 0 a 9 se repetindo 3 vezes (grupo de 3 dígitos)
	* pode acontecer 0 ou mais vezes
	([0-9]{3}) está entre parentese pois a expressão completa (um número de 3 digitos) será usada no operador de repetição + (deve haver pelo menos 3 digitos)
```

11. Começa com 1 seguido de blocos de 2 dígitos 
```regex
ˆ1([0-9]{2})+$

	→Explicação:
	ˆ1 começa com 1 
	[0-9] qualquer número de 0 a 9
	+ deve ter 2 ou 4 ou 6... após o 1
	se fosse o * apenas o 1 iria validar pois poderia ter 0 ou mais vezes os 2 dígitos
	([0-9]{2}) está entre parentese porque é o que tem que aparecer 1 ou mais vezes 
	se não usasse o parantese (^1[0-9]{2}+$) o + seria ignorado pois não faria sentido, e o programa seria para achar um número que começa com 1 e tem exatamente dois dígitos
```

12. Quantidade de dígitos ≤ 2 ou ≥ 4 (exclui exatamente 3)
```regex
ˆ[0-9]{0,2}|[0-9]{4,}$

	→Explicação:
	[0-9]{0,2} significa um número com no mínimo 0 digitos e no máximo dois 
	| significa ou
	[0-9]{4,} significa um número com no mínimo 4 dígitos e sem um valor máximo
	ou seja, um número com 0 a 2 dígitos ou de 4 a infinitos dígitos (matematica discreta)
```

13. Começa com pelo menos 2 zeros seguidos de qualquer quantidade de uns
```
ˆ0{2,}1*$

	→Explicação:
	ˆ0{2,} começa com no mínimo 2 zeros 
	1* repete o 1 de 0 a infinitas vezes
```
