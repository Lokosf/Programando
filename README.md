#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define N 5

int main() {
    char mar[N][N];
    int navioLinha, navioColuna, acertos = 0, tentativas = 0;
    int i, j, l, c;

    srand(time(NULL));

    // inicia o mar com '~'
    for (i = 0; i < N; i++)
        for (j = 0; j < N; j++)
            mar[i][j] = '~';

    // coloca navio horizontal de 3 posições
    navioLinha = rand() % N;
    navioColuna = rand() % (N - 2);
    for (j = navioColuna; j < navioColuna + 3; j++)
        mar[navioLinha][j] = 'S';

    printf("BATALHA NAVAL SIMPLES %dx%d\n", N, N);
    printf("Tente afundar o navio de 3 partes!\n");

    while (acertos < 3) {
        printf("\nSeu tiro (linha 0-%d e coluna 0-%d): ", N-1, N-1);
        scanf("%d %d", &l, &c);

        if (l < 0 || l >= N || c < 0 || c >= N) {
            printf("Coordenada invalida.\n");
            continue;
        }

        if (mar[l][c] == 'S') {
            printf("Acertou!\n");
            mar[l][c] = 'X';
            acertos++;
        } else if (mar[l][c] == '~') {
            printf("Agua.\n");
            mar[l][c] = 'o';
        } else {
            printf("Ja atirou aqui.\n");
        }

        tentativas++;
    }

    printf("\nParabens! Voce afundou o navio em %d tentativas.\n", tentativas);

    // mostra o tabuleiro final
    for (i = 0; i < N; i++) {
        for (j = 0; j < N; j++)
            printf("%c ", mar[i][j]);
        printf("\n");
    }

    return 0;
}
