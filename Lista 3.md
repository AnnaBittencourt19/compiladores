1) ```regex
^10[0-9]*$
     10 (começa com 10)  
[0-9]* (qualquer número de 0-9 após o 10 ou nenhum após o `*`)
2) ```regex
^[0-9]*111$
     [0-9]*(começa com qualquer número o número que começa não é importante * qualque numero de 0-9)  
111 (o final que importa, ter três 1 consecutivos no final)
3) ```regex
^1[0-9]*0$
     1 começa com 1
     [0-9]* qualquer número de 0-9
     0 termina com 0
 4) ```regex
^(.*1){3,}.*$
	(.*1) = Qualquer número antes de 1
	{3,} = repete pelo menos 3x o 1
	 (.*) = Qualquer número depois do um
 5) ```regex
^(.*0101).*$
	(.*0101) = qualquer número antes(.*) de 0101
	 .* = Qualquer número depois de 0101
 6) ```regex
^[0-9]{3}$
	[0-9] = Número de 0 a 9
	{3} = Com 3 dígitos 
 7) ```regex
^[0-9]{3,}$
	[0-9] = Número de 0 a 9
	{3,} = Com no mínimo 3 dígitos ({min,max})
 8) ```regex
^[0-9][0-9]0.*$
	[0-9] = Número de 0 a 9
	0 = O 0 está depois de dois [0-9] porque ele tem que ser o terceiro digito
	.* = Qualquer caracter
 9) ```regex
^[0-9]{,3}$
	[0-9] = Número de 0 a 9
	{,3} = No máximo 3 caracteres {min,max}
	{} = é sobre tamanho

 10) ```regex
^([0-9]{3})+$
	[0-9] = Número de 0 a 9
	{3} = Três caracteres
	{} = é sobre tamanho
	+ = repete os 3 números, então 6, 9..., repita mais vezes oq foi dito anteriormente


^1([0-9]*[ˆ0])?$
? = pode ou não

13) ^[0-9]([0-9]{2})*$
14) ˆ[0-9]*({,2}|{4,})
15) ˆ0{2,} 1{,}
