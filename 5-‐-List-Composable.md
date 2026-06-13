# Relatório - List Composable

**Desenvolvedor:** Caio Cesar

## Introdução
Implementação da tela de visualização de senhas utilizando Jetpack Compose. A UI foi dividida em componentes menores para melhor organização e reutilização, integrando-se ao `ListViewModel` para exibição reativa dos dados.

## Implementação

### Checklist
- [x] Utilizar `Scaffold` para a estrutura base da tela
- [x] Implementar `LazyColumn` para exibição eficiente da lista de senhas
- [x] Integrar a função `AddButton` no `floatingActionButton` do Scaffold
- [x] Utilizar a função `ListItem` para renderizar cada item da lista
- [x] Implementar tela de carregamento (`LoadingScreen`)
- [x] Conectar o estado do `ListViewModel` (`listViewState`) à UI

### Detalhes da Implementação

#### ui/screens/list/List.kt

**Composição da Tela:** A tela é composta por `ListView` (que obtém o ViewModel), `ListScreen` (que define o Scaffold) e `ListItemContent` (que decide o que exibir com base no estado):

```kotlin
@Composable
fun ListView(
    viewModel: ListViewModel = hiltViewModel(),
    navigateToAdd: () -> Unit,
    navigateToEdit: (PasswordInfo) -> Unit,
    navigateToSettings: () -> Unit
) {
    ListScreen(
        state = viewModel.listViewState,
        navigateToAdd = navigateToAdd,
        navigateToEdit = navigateToEdit,
        navigateToSettings = navigateToSettings
    )
}

@Composable
fun ListScreen(
    state: ListViewState,
    navigateToAdd: () -> Unit,
    navigateToEdit: (PasswordInfo) -> Unit,
    navigateToSettings: () -> Unit
) {
    Scaffold(
        topBar = {
            TopBarComponent(
                navigateToSettings = navigateToSettings,
                navigateToSensores = {}
            )
        },
        floatingActionButton = {
            AddButton(onClick = navigateToAdd)
        }
    ) { paddingValues ->
        ListItemContent(
            modifier = Modifier.padding(paddingValues),
            listState = state,
            navigateToEdit = navigateToEdit
        )
    }
}
```

**Lógica de Conteúdo e LazyColumn:** O componente `ListItemContent` gerencia a transição entre o estado de carregamento e a exibição da lista real:

```kotlin
@Composable
fun ListItemContent(
    modifier: Modifier,
    listState: ListViewState,
    navigateToEdit: (password: PasswordInfo) -> Unit
) {
    when {
        !listState.isCollected -> {
            LoadingScreen()
        }
        else -> {
            LazyColumn(
                modifier = modifier.fillMaxSize()
            ) {
                items(listState.passwordList.size) { index ->
                    ListItem(
                        listState.passwordList[index],
                        navigateToEdit
                    )
                }
            }
        }
    }
}
```

#### Componentes de Apoio
- **ListItem:** Exibe as informações de uma senha individual (`name` e `login`) com uma imagem de logo e um ícone de navegação. É clicável para acionar a edição.
- **AddButton:** Implementação de um `FloatingActionButton` personalizado usando o ícone `Add`.
- **LoadingScreen:** Exibe uma mensagem centralizada "Carregando" enquanto os dados não são coletados.

## Conclusão
A tela de lista foi finalizada com sucesso, apresentando uma separação clara entre a lógica de estado e a representação visual. A utilização de componentes específicos para cada parte da tela facilita a manutenção e garante uma interface de usuário responsiva e intuitiva.
