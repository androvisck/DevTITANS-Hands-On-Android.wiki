# Relatório - Banco de Dados das Senhas

**Desenvolvedor:** André França

## Introdução
Criação do banco de dados que vai guardar as senhas do nosso aplicativo. Foi utilizada a biblioteca Room do Android para persistência local, com injeção de dependências via Hilt.

## Implementação

### Checklist
- [X]  dao/PasswordDao
- [X]  model/Password
- [X]  repository/PasswordDBStore
- [X]  adicionar PasswordDBStore como parametro de ListViewModel
- [X]  Prover PasswordDBStore em data/di/DataDiModule

### Detalhes da Implementação

#### model/Password.kt
Criada a entidade do Room com a anotação `@Entity(tableName = "passwords")` contendo os campos:
- `id: Int` — PrimaryKey com autoGenerate
- `name: String` — Nome do serviço
- `login: String` — Login do usuário
- `password: String` — Senha armazenada
- `notes: String? = null` — Campo opcional para observações

Também foi criada a classe `PasswordInfo` para uso na UI (com `Parcelable` e `Serializable`), junto com funções de extensão `toInfo()` e `asEntity()` para converter entre as duas representações.

#### data/PlainTextDatabase.kt
Criada a classe abstrata `PlainTextDatabase` extendendo `RoomDatabase`, registrando a entidade `Password` e expondo o DAO via `passwordDao()`.

#### dao/BaseDao.kt
Criada a interface genérica `BaseDao<T>` com operações CRUD básicas:
- `insert()` — Inserir com `OnConflictStrategy.REPLACE`
- `insertAll()` — Inserir múltiplos registros
- `update()` — Atualizar registro
- `delete()` — Deletar registro

#### dao/PasswordDao.kt
Criada a classe abstrata `PasswordDao` extendendo `BaseDao<Password>` com as consultas:
- `getAll()` — Retorna `Flow<List<Password>>` ordenado por nome (para observação em tempo real)
- `getById(id: Int)` — Retorna `Password?` suspend (busca por ID)

#### repository/PasswordDBStore.kt
Criada a interface `PasswordDBStore` com os métodos:
- `getList()` — Retorna Flow da lista de senhas
- `add()` — Insere nova senha
- `update()` — Atualiza senha existente
- `get()` — Busca senha por ID
- `save()` — Salva (insere ou atualiza baseado no ID)
- `isEmpty()` — Verifica se a tabela está vazia

Implementada a classe `LocalPasswordDBStore` que delega todas as operações para o `PasswordDao`.

#### data/di/DataDiModule.kt
Criado o módulo Hilt `DataDiModule` com as provides:
- `provideDatabase()` — Instância singleton do Room database ("plaintext_database")
- `providePasswordDao()` — DAO extraído do database
- `providePasswordDBStore()` — Interface `PasswordDBStore` mapeada para `LocalPasswordDBStore`

## Conclusão
O banco de dados foi implementado com sucesso e as senhas do aplicativo estão sendo salvas. A arquitetura segue o padrão Repository com Room, Hilt para injeção de dependências, e Flow para observação reativa dos dados.