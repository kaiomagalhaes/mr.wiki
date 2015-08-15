<pre>
Universidade Federal de Goiás
Engenharia de Software
Prática em engenharia de software
Fábio Nogueira de Lucena


Modelo de serialização de dados em JSON de cada uma das classes do MR


SUMÁRIO

1.Classes-folha (simples)
1.1.DvBoolean
{
	“value”: boolean
}

1.2.DvIdentifier
{
	“issuer”: String (required),
	“assigner”: String (required),
	“id”: String (required),
	“type”: String (required)
}


2.Classes compostas (complexas)

3.Método toJSON()
String toJSON(){
	for(int i=0; i<totalObjetos(); i++){
		if(obtemTipo(idObjeto) == 30){ // obtem tipo de um objeto
			
buildJson(30)
				
//...
		}
		// um caso contemplando cada uma das 150 e muitas classes
	}
}
</pre>