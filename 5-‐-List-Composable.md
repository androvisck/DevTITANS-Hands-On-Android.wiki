# Relatório - List Composable

**Desenvolvedor:** Caio Cesar

## Introdução
Implementação da tela de visualização de senhas (`ListView`) utilizando Jetpack Compose. A tela foi estruturada para exibir de forma reativa os dados provenientes do `ListViewModel`, permitindo a navegação para criação e edição de registros.

## Implementação

### Checklist
- [x] Utilizar `Scaffold` para a estrutura base da tela
- [x] Implementar `LazyColumn` para exibição eficiente da lista de senhas
- [x] Integrar a função `AddButton` no `floatingActionButton` do Scaffold
- [x] Utilizar a função `ListItem` para renderizar cada item da lista
- [x] Conectar o estado do `ListViewModel` (`listViewState`) à UI

### Detalhes da Implementação

#### ui/screens/list/List.kt

**Estrutura Principal:** A função `ListView` utiliza um `Scaffold` para gerenciar os componentes de layout material, como a barra superior e o botão de ação flutuante:

```kotlin
@Composable
fun ListView(
    navigateToAdd: () -> Unit,
    navigateToEdit: (PasswordInfo) -> Unit,
    navigateToSettings: () -> Unit,
    viewModel: ListViewModel = hiltViewModel()
) {
    val state = viewModel.listViewState

    Scaffold(
        topBar = {
            TopBarComponent(
                navigateToSettings = navigateToSettings,
                navigateToSensores = { /* Navegação para sensores */ }
            )
        },
        floatingActionButton = {
            AddButton(onClick = navigateToAdd)
        }
    ) { paddingValues ->
        // Conteúdo da lista
    }
}
```

**Exibição da Lista:** Dentro do conteúdo do `Scaffold`, foi implementada uma `LazyColumn`. Esta coluna carrega apenas os itens visíveis na tela, otimizando a performance. Para cada item na lista do ViewModel, a função `ListItem` é chamada:

```kotlin
LazyColumn(
    modifier = Modifier
        .fillMaxSize()
        .padding(paddingValues)
) {
    items(state.passwordList) { passwordInfo ->
        ListItem(
            passwordInfo = passwordInfo,
            onClick = { navigateToEdit(passwordInfo) }
        )
    }
}
```

#### Componentes Utilizados
- **TopBarComponent:** Barra superior customizada que oferece acesso às configurações e informações "Sobre".
- **AddButton:** Botão flutuante (FAB) posicionado no canto inferior direito para acionar a criação de novas senhas.
- **ListItem:** Componente especializado que recebe um objeto `PasswordInfo` e exibe o nome do serviço e o usuário, com um ícone indicando a possibilidade de edição.

## Conclusão
A tela de lista foi finalizada com sucesso, seguindo as melhores práticas do Jetpack Compose. A utilização de `LazyColumn` em conjunto com o `Flow` do banco de dados garante que a UI seja atualizada automaticamente sempre que houver mudanças nos dados, proporcionando uma experiência fluida ao usuário.
