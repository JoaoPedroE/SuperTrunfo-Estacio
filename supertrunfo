# SuperTrunfo-Estacio
Jogo de supertrunfo criado para matéria da faculdade.
#include <stdio.h>
#include <string.h>

// Constantes para os atributos
#define ATTR_POPULACAO 1
#define ATTR_AREA 2
#define ATTR_PIB 3
#define ATTR_PONTOS_TURISTICOS 4
#define ATTR_DENSIDADE 5
#define ATTR_PIB_PER_CAPITA 6

// Estrutura de dados que representa uma carta do Super Trunfo
typedef struct {
    char estado;                // Letra do estado (A, B, C...) – identificação simbólica
    char codigo[5];             // Código curto, tipo "A01"
    char nome[50];              // Nome da cidade ou país
    unsigned long int populacao;// População total
    float area;                 // Área em km²
    float pib;                  // PIB total (valor simbólico)
    int pontos_turisticos;      // Quantos pontos turísticos tem
    float densidade;            // Calculado automaticamente
    float pib_per_capita;       // Calculado automaticamente
} Carta;

// Função que calcula densidade e PIB per capita da carta
void calcular_campos(Carta *carta) {
    if (carta->area != 0)
        carta->densidade = (float)carta->populacao / carta->area;
    else
        carta->densidade = 0;

    if (carta->populacao != 0)
        carta->pib_per_capita = carta->pib / carta->populacao;
    else
        carta->pib_per_capita = 0;
}

// Função que imprime os dados da carta na tela
void mostrar_carta(Carta c) {
    printf("\n----- %s -----\n", c.nome);
    printf("Estado: %c | Codigo: %s\n", c.estado, c.codigo);
    printf("Populacao: %lu\n", c.populacao);
    printf("Area: %.2f km²\n", c.area);
    printf("PIB: %.2f bilhões\n", c.pib);
    printf("Pontos Turisticos: %d\n", c.pontos_turisticos);
    printf("Densidade Populacional: %.2f hab/km²\n", c.densidade);
    printf("PIB per Capita: %.2f\n", c.pib_per_capita);
}

// Função que retorna o valor de um atributo da carta, com base na escolha do jogador
float get_valor_atributo(Carta c, int atributo) {
    switch (atributo) {
        case ATTR_POPULACAO: return c.populacao;
        case ATTR_AREA: return c.area;
        case ATTR_PIB: return c.pib;
        case ATTR_PONTOS_TURISTICOS: return c.pontos_turisticos;
        case ATTR_DENSIDADE: return c.densidade;
        case ATTR_PIB_PER_CAPITA: return c.pib_per_capita;
        default: return 0;
    }
}

// Retorna o nome textual do atributo (pra deixar bonito na tela)
const char* nome_atributo(int atributo) {
    switch (atributo) {
        case ATTR_POPULACAO: return "Populacao";
        case ATTR_AREA: return "Area";
        case ATTR_PIB: return "PIB";
        case ATTR_PONTOS_TURISTICOS: return "Pontos Turisticos";
        case ATTR_DENSIDADE: return "Densidade Populacional";
        case ATTR_PIB_PER_CAPITA: return "PIB per Capita";
        default: return "Desconhecido";
    }
}

// Função que compara duas cartas por um atributo
// Regra: maior vence, exceto densidade (menor vence)
int comparar(Carta a, Carta b, int atributo) {
    float va = get_valor_atributo(a, atributo);
    float vb = get_valor_atributo(b, atributo);

    if (atributo == ATTR_DENSIDADE) { // densidade: menor vence
        if (va < vb) return 1;   // carta A venceu
        else if (va > vb) return -1; // carta B venceu
        else return 0;            // empate
    } else {
        if (va > vb) return 1;
        else if (va < vb) return -1;
        else return 0;
    }
}

// Função para ler inteiros dentro de um intervalo com validação
int ler_int_intervalo(int min, int max, const char* mensagem) {
    int valor;
    while (1) {
        printf("%s", mensagem);
        if (scanf("%d", &valor) == 1 && valor >= min && valor <= max) {
            return valor;
        }
        printf("Valor inválido! Digite um número entre %d e %d.\n", min, max);
        // Limpa o buffer do teclado
        while (getchar() != '\n');
    }
}

// Função para exibir menu de atributos
void mostrar_menu_atributos() {
    printf("\nEscolha o atributo:\n");
    printf("1- Populacao | 2- Area | 3- PIB | 4- Pontos Turisticos\n");
    printf("5- Densidade | 6- PIB per Capita\n");
    printf("Observação: Para Densidade, o menor valor vence!\n");
}

int main() {
    // Criamos as cartas já preenchidas (sem precisar digitar nada)
    // Os valores são simbólicos, apenas para demonstrar o jogo

    Carta cartas[5] = {
        {'A', "A01", "São Paulo", 12300000, 1521.11, 699.28, 25},   // População e PIB altos
        {'B', "B01", "Blumenau", 366000, 519.83, 28.56, 10},       // Cidade média
        {'C', "C01", "Goiânia", 1536000, 739.50, 55.20, 15},       // Capital intermediária
        {'D', "D01", "Curitiba", 1964000, 435.04, 63.10, 18},      // Exemplo 1
        {'E', "E01", "Fortaleza", 2687000, 314.93, 74.50, 22}      // Exemplo 2
    };

    // Calculamos automaticamente densidade e PIB per capita pra todas
    for (int i = 0; i < 5; i++) {
        calcular_campos(&cartas[i]);
    }

    printf("===== SUPER TRUNFO C - VERSAO DEMONSTRATIVA =====\n");
    printf("Temos 5 cartas predefinidas no baralho:\n");

    for (int i = 0; i < 5; i++) {
        mostrar_carta(cartas[i]);
    }

    printf("\nAgora vamos jogar uma rodada!\n");

    // Usando a função de validação para escolher cartas
    int c1 = ler_int_intervalo(0, 4, "Escolha a carta 1 (0 a 4): ");
    int c2 = ler_int_intervalo(0, 4, "Escolha a carta 2 (0 a 4): ");

    if (c1 == c2) {
        printf("Erro: As cartas devem ser diferentes!\n");
        return 1;
    }

    printf("\nComparando: %s VS %s\n", cartas[c1].nome, cartas[c2].nome);
    mostrar_menu_atributos();
    
    int atributo = ler_int_intervalo(1, 6, "Digite sua escolha (1-6): ");

    int resultado = comparar(cartas[c1], cartas[c2], atributo);
    float v1 = get_valor_atributo(cartas[c1], atributo);
    float v2 = get_valor_atributo(cartas[c2], atributo);

    printf("\nAtributo escolhido: %s\n", nome_atributo(atributo));
    printf("%s: %.2f\n", cartas[c1].nome, v1);
    printf("%s: %.2f\n", cartas[c2].nome, v2);

    if (resultado == 1)
        printf("\n🏆 %s venceu!\n", cartas[c1].nome);
    else if (resultado == -1)
        printf("\n🏆 %s venceu!\n", cartas[c2].nome);
    else
        printf("\n🤝 Empate!\n");

    printf("\nFim da rodada.\n");
    return 0;
}
