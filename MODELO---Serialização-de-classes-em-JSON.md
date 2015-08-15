<pre>
UNIVERSIDADE FEDERAL DE GOIÁS
ENGENHARIA DE SOFTWARE
Prática em engenharia de software
Fábio Nogueira de Lucena


Modelo de serialização de dados em JSON de cada uma das classes do MR


SUMÁRIO

1.Classes-folha (simples)
1.1.DvBoolean
1.2.DvIdentifier
2.Classes compostas (complexas)
3.Método toJSON()

1.Classes-folha (simples)
1.1.DvBoolean
{
	value: boolean
}

1.2.DvIdentifier
{
	issuer: String (required),
	assigner: String (required),
	id: String (required),
	type: String (required)
}

2.Classes compostas (complexas)

3.Método toJSON()

</pre>