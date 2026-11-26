
package com.example.minhastarefas

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Delete
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.style.TextDecoration
import androidx.compose.ui.unit.dp
import androidx.navigation.NavType
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController

// MODELO DA TAREFA
data class Tarefa(
    val id: Int,
    val titulo: String,
    val concluida: Boolean = false
)

// ACTIVITY PRINCIPAL
class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            MaterialTheme {
                AplicativoTarefas()
            }
        }
    }
}

// APLICATIVO
@Composable
fun AplicativoTarefas() {

    val navController = rememberNavController()

    // VARIÁVEL 1: LISTA DE TAREFAS
    var listaDeTarefas by remember {
        mutableStateOf(
            listOf(
                Tarefa(1, "Estudar Kotlin"),
                Tarefa(2, "Fazer atividade do curso"),
                Tarefa(3, "Organizar os estudos")
            )
        )
    }

    // VARIÁVEL 2: TEXTO DA NOVA TAREFA
    var textoNovaTarefa by remember {
        mutableStateOf("")
    }

    // VARIÁVEL 3: TAREFA SELECIONADA
    var tarefaSelecionada by remember {
        mutableStateOf<Tarefa?>(null)
    }

    // CONTROLE DO PRÓXIMO ID
    var proximoId by remember {
        mutableIntStateOf(4)
    }

    NavHost(
        navController = navController,
        startDestination = "lista"
    ) {

        // PRIMEIRA TELA
        composable("lista") {

            TelaLista(
                listaDeTarefas = listaDeTarefas,
                textoNovaTarefa = textoNovaTarefa,

                aoDigitar = {
                    textoNovaTarefa = it
                },

                aoAdicionar = {

                    if (textoNovaTarefa.isNotBlank()) {

                        listaDeTarefas = listaDeTarefas + Tarefa(
                            id = proximoId,
                            titulo = textoNovaTarefa.trim()
                        )

                        proximoId++
                        textoNovaTarefa = ""
                    }
                },

                aoMarcar = { id ->

                    listaDeTarefas = listaDeTarefas.map { tarefa ->

                        if (tarefa.id == id) {
                            tarefa.copy(
                                concluida = !tarefa.concluida
                            )
                        } else {
                            tarefa
                        }
                    }
                },

                aoExcluir = { id ->

                    listaDeTarefas = listaDeTarefas.filter {
                        it.id != id
                    }
                },

                aoSelecionar = { tarefa ->

                    tarefaSelecionada = tarefa

                    navController.navigate("detalhes")
                }
            )
        }

        // SEGUNDA TELA
        composable("detalhes") {

            val tarefa = tarefaSelecionada

            if (tarefa != null) {

                TelaDetalhes(
                    tarefa = tarefa,
                    aoVoltar = {
                        navController.popBackStack()
                    }
                )
            }
        }
    }
}

// TELA PRINCIPAL
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun TelaLista(
    listaDeTarefas: List<Tarefa>,
    textoNovaTarefa: String,
    aoDigitar: (String) -> Unit,
    aoAdicionar: () -> Unit,
    aoMarcar: (Int) -> Unit,
    aoExcluir: (Int) -> Unit,
    aoSelecionar: (Tarefa) -> Unit
) {

    Scaffold(

        topBar = {
            TopAppBar(
                title = {
                    Text("Minhas Tarefas")
                }
            )
        }

    ) { padding ->

        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(padding)
                .padding(16.dp)
        ) {

            Text(
                text = "Organize suas atividades",
                style = MaterialTheme.typography.titleMedium
            )

            Spacer(modifier = Modifier.height(12.dp))

            // CAMPO DE TEXTO
            OutlinedTextField(
                value = textoNovaTarefa,
                onValueChange = aoDigitar,
                label = {
                    Text("Digite uma nova tarefa")
                },
                modifier = Modifier.fillMaxWidth(),
                singleLine = true
            )

            Spacer(modifier = Modifier.height(10.dp))

            // BOTÃO ADICIONAR
            Button(
                onClick = aoAdicionar,
                modifier = Modifier.fillMaxWidth()
            ) {
                Text("Adicionar tarefa")
            }

            Spacer(modifier = Modifier.height(24.dp))

            // TÍTULO DA LISTA
            Text(
                text = "Minha lista de tarefas",
                style = MaterialTheme.typography.titleLarge
            )

            Spacer(modifier = Modifier.height(12.dp))

            // LISTAGEM
            if (listaDeTarefas.isEmpty()) {

                Text(
                    text = "Nenhuma tarefa cadastrada.",
                    color = MaterialTheme.colorScheme.onSurfaceVariant
                )

            } else {

                LazyColumn(
                    modifier = Modifier.fillMaxWidth()
                ) {

                    items(
                        items = listaDeTarefas,
                        key = { it.id }
                    ) { tarefa ->

                        Row(
                            modifier = Modifier
                                .fillMaxWidth()
                                .clickable {
                                    aoSelecionar(tarefa)
                                }
                                .padding(vertical = 8.dp),
                            verticalAlignment = Alignment.CenterVertically
                        ) {

                            // CHECKBOX
                            Checkbox(
                                checked = tarefa.concluida,
                                onCheckedChange = {
                                    aoMarcar(tarefa.id)
                                }
                            )

                            // NOME DA TAREFA
                            Text(
                                text = tarefa.titulo,
                                modifier = Modifier.weight(1f),
                                textDecoration =
                                    if (tarefa.concluida) {
                                        TextDecoration.LineThrough
                                    } else {
                                        TextDecoration.None
                                    }
                            )

                            // BOTÃO EXCLUIR
                            IconButton(
                                onClick = {
                                    aoExcluir(tarefa.id)
                                }
                            ) {

                                Icon(
                                    imageVector = Icons.Default.Delete,
                                    contentDescription = "Excluir tarefa",
                                    tint = MaterialTheme.colorScheme.error
                                )
                            }
                        }

                        HorizontalDivider()
                    }
                }
            }
        }
    }
}

// TELA DE DETALHES
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun TelaDetalhes(
    tarefa: Tarefa,
    aoVoltar: () -> Unit
) {

    Scaffold(

        topBar = {
            TopAppBar(
                title = {
                    Text("Detalhes da Tarefa")
                }
            )
        }

    ) { padding ->

        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(padding)
                .padding(24.dp),
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.Center
        ) {

            Text(
                text = "Tarefa selecionada:",
                style = MaterialTheme.typography.titleMedium
            )

            Spacer(modifier = Modifier.height(16.dp))

            Text(
                text = tarefa.titulo,
                style = MaterialTheme.typography.headlineMedium
            )

            Spacer(modifier = Modifier.height(24.dp))

            // STATUS DA TAREFA
            if (tarefa.concluida) {

                Text(
                    text = "Status: Concluída",
                    color = MaterialTheme.colorScheme.primary,
                    style = MaterialTheme.typography.titleLarge
                )

            } else {

                Text(
                    text = "Status: Pendente",
                    color = MaterialTheme.colorScheme.error,
                    style = MaterialTheme.typography.titleLarge
                )
            }

            Spacer(modifier = Modifier.height(32.dp))

            // BOTÃO VOLTAR
            Button(
                onClick = aoVoltar,
                modifier = Modifier.fillMaxWidth()
            ) {
                Text("Voltar")
            }
        }
    }
}
