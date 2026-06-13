Tela de Cadastro e Edição de Senhas

Este documento descreve a atividade de desenvolvimento da tela responsável por receber dados para inserção de uma nova senha ou edição de uma senha já existente utilizando Jetpack Compose.
---

Responsável: Daniele Greice


## 💻 Código Fonte Implementado

```kotlin
import androidx.compose.foundation.layout.*
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.ArrowBack
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun EditList(
    args: Screen.EditList,
    navigateBack: () -> Unit,
    savePassword: (password: PasswordInfo) -> Unit
) {
    // Definição e inicialização dos estados dos campos de texto
    var nome by rememberSaveable {
        mutableStateOf(args.password.name)
    }

    var usuario by rememberSaveable {
        mutableStateOf(args.password.login)
    }

    var senha by rememberSaveable {
        mutableStateOf(args.password.password)
    }

    var notas by rememberSaveable {
        mutableStateOf(args.password.notes ?: "")
    }

    // 1. Scaffold estruturando a barra superior (TopAppBar) dinamicamente
    Scaffold(
        topBar = {
            TopAppBar(
                title = {
                    Text(
                        if (args.password.id == 0)
                            "Nova Senha"
                        else
                            "Editar Senha"
                    )
                },
                navigationIcon = {
                    IconButton(onClick = navigateBack) {
                        Icon(
                            Icons.AutoMirrored.Filled.ArrowBack,
                            contentDescription = "Voltar"
                        )
                    }
                }
            )
        }
    ) { paddingValues ->

        // Layout vertical contendo o formulário
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
                .padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(12.dp)
        ) {

            // Campos de entrada de texto
            OutlinedTextField(
                value = nome,
                onValueChange = { nome = it },
                label = { Text("Nome") },
                modifier = Modifier.fillMaxWidth()
            )

            OutlinedTextField(
                value = usuario,
                onValueChange = { usuario = it },
                label = { Text("Usuário") },
                modifier = Modifier.fillMaxWidth()
            )

            OutlinedTextField(
                value = senha,
                onValueChange = { senha = it },
                label = { Text("Senha") },
                modifier = Modifier.fillMaxWidth()
            )

            OutlinedTextField(
                value = notas,
                onValueChange = { notas = it },
                label = { Text("Notas") },
                modifier = Modifier
                    .fillMaxWidth()
                    .height(120.dp)
            )

            // Empurra o botão para a parte inferior da tela
            Spacer(modifier = Modifier.weight(1f))

            // Botão de ação para salvar as alterações
            Button(
                onClick = {
                    savePassword(
                        PasswordInfo(
                            id = args.password.id,
                            name = nome,
                            login = usuario,
                            password = senha,
                            notes = notas
                        )
                    )
                    navigateBack()
                },
                modifier = Modifier.fillMaxWidth()
            ) {
                Text("Salvar")
            }
        }
    }
}