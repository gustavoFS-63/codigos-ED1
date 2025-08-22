#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX 100
#define MAX_NOME 128
#define MAX_TELE 16
#define ARQUIVO "agenda.csv"

typedef struct {
    int ID;
    char nome[MAX_NOME];
    char telefone[MAX_TELE];
} contato;

void cadastro(contato *lista, int *id);
void remover(contato *lista, int *id);
void buscar(contato *lista, int *id);
void listar(contato *lista, int *id);
void salvar(contato *lista, int *id);
void carregar(contato *lista, int *id);

int main() {
    contato lista[MAX];
    short op1;
    int id = 0;

    carregar(lista, &id);

    printf("-------------MENU------------\n\n");
    
    do {
        printf("[1] = Cadastrar um novo contato.\n[2] = Apagar um contato.\n[3] = Buscar um contato.\n[4] = Listar os contatos.\n[5] = Salvar e Sair\n");
        scanf("%hd", &op1);

        switch (op1) {
            case 1:
                cadastro(lista, &id);
                break;
            case 2:
                remover(lista, &id);
                break;
            case 3:
                buscar(lista, &id);
                break;
            case 4:
                listar(lista, &id);
                break;
            case 5:
                salvar(lista, &id);
                printf("Agenda salva com sucesso! Saindo...\n");
                break;
            default:
                printf("Opção inválida. Tente novamente.\n");
        }

    } while (op1 != 5);

    return 0;
}

void cadastro(contato *lista, int *id) {
    int c, op1;

    printf("Quantos contatos serão adicionados ?\n");
    scanf("%d", &c);

    if (c + *id > MAX) {
        printf("Limite de contatos atingido!\n");
        return;
    }

    for (int i = 0; i < c; i++) {
        lista[*id].ID = *id + 1;
        printf("\nDigite o nome da pessoa %d: ", i + 1);
        scanf(" %[^\n]s", lista[*id].nome); 
        printf("\nO contato é telefone fixo ?[1]= sim,[2]=não.\n");
        scanf("%d", &op1);

        if (op1 == 1) {
                do{
                    printf("\nDigite o telefone fixo da %d pessoa: ",i+1);
                    scanf(" %s", lista[*id].telefone);
                    if(lista[*id].telefone[8]  != '-'){
                        printf("Esse telefone não é fixo!");
                    }
                }while(lista[*id].telefone[8]  != '-');
        }else{
                 do{
                    printf("Digite o celular da %d pessoa: ",i+1);
                    scanf(" %s", lista[*id].telefone);
                    if(lista[*id].telefone[9] != '-'){
                        printf("\nEsse número não é celular!");
                    }
                }while(lista[*id].telefone[9]  != '-');
            }
        (*id)++;
       }
    printf("\nContatos cadastrados com sucesso!\n");
}

void remover(contato *lista, int *id) {
    int c, encontrado = 0;
    
    printf("Digite o ID que deseja remover da lista: ");
    scanf("%d", &c);

    for (int i = 0; i < *id; i++) {
        if (lista[i].ID == c) {
            lista[i].ID = -1;
            strcpy(lista[i].nome, " ");
            strcpy(lista[i].telefone, " ");
            printf("O contato foi removido!\n");
            encontrado = 1;
            break;
        }
    }

    if (!encontrado) {
        printf("Esse contato não existe!\n");
    }
}

void buscar(contato *lista, int *id) {
    int op1, t, encontrado = 0;
    char telef[MAX_TELE];
    char name[MAX_NOME];

    printf("[1] = Buscar por telefone.\n[2] = Buscar por nome.\n");
    scanf("%d", &op1);

    if (op1 == 1) {
        printf("O numero é fixo ?[1] = sim,[2] = não\n");
        scanf("%d", &t);
        printf("Digite o telefone que deseja buscar:\n");
        scanf(" %19s", telef);

        for (int i = 0; i < *id; i++) {
            if (strcmp(telef, lista[i].telefone) == 0) {
                printf("Contato encontrado!\n");
                printf("ID %d: Nome: %s, telefone: %s\n", lista[i].ID, lista[i].nome, lista[i].telefone);
                encontrado = 1;
                break;
            }
        }

        if (!encontrado) {
            printf("Esse contato não existe!\n");
        }
    } else {
        printf("Digite o nome que deseja buscar:\n");
        scanf(" %[^\n]s", name);

        for (int i = 0; i < *id; i++) {
            if (strcmp(name, lista[i].nome) == 0) {
                printf("Contato encontrado!\n");
                printf("ID %d: Nome: %s, telefone: %s\n", lista[i].ID, lista[i].nome, lista[i].telefone);
                encontrado = 1;
                break;
            }
        }

        if (!encontrado) {
            printf("Esse contato não existe!\n");
        }
    }
}

void listar(contato *lista, int *id) {
    if (*id == 0) {
        printf("Não há contatos cadastrados.\n");
    } else {
        printf("Contatos cadastrados:\n");
        for (int i = 0; i < *id; i++) {
            if (lista[i].ID != -1) { 
                printf("ID %d: Nome: %s, Telefone: %s\n", lista[i].ID, lista[i].nome, lista[i].telefone);
            }
        }
    }
}

void salvar(contato *lista, int *id) {

    FILE *arquivo = fopen(ARQUIVO, "w");
    if (arquivo == NULL) {
        printf("Erro ao abrir o arquivo para salvar.\n");
        return;
    }

    for (int i = 0; i < *id; i++) {
        if (lista[i].ID != -1) { 
            fprintf(arquivo, "ID %d,Nome: %s,Telefone: %s\n", lista[i].ID, lista[i].nome, lista[i].telefone);
        }
    }
    fclose(arquivo);
}

void carregar(contato *lista, int *id) {
    FILE *arquivo = fopen(ARQUIVO, "r");
    if (arquivo == NULL) {
        printf("Nenhum arquivo encontrado. Iniciando com uma agenda vazia.\n");
        return;
    }

    while (fscanf(arquivo, "%d,%127[^,],%15s\n", &lista[*id].ID, lista[*id].nome, lista[*id].telefone) == 3) {
        (*id)++;
    }

    fclose(arquivo);
}
