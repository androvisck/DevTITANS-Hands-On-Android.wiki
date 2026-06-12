androvisck
yesterday (edited)
Descrição
Antes de criar o ListViewModel precisamos criar o banco de dados que vai guardar as senhas do nosso aplicativo.

Dicas
Use o material de apoio na pagina "Room" e "Hilt" e o codigo fonte do JetCaster como referencia para criar a tabela, linhas e o Store Password

Requisitos
A tabela deve ser chamar "passwords"
Campos:
id : Int
name : String
login : String
password: String
notes : String? = null

O ultimo campo é opcional, e "? = null" é a forma de representar isso na data class

Checklist
 dao/PasswordDao
 model/Password
 repository/PasswordDBStore
 adicionar PasswordDBStore como parametro de ListViewModel
 Prover PasswordDBStore em data/di/DataDiModule
Relatório
Liste os responsáveis