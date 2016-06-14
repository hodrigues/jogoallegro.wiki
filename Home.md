`#include <allegro.h>
#include <cstdlib>
#include <time.h>
#include "matriz.h"

BITMAP *buffer;
int y, pontos, tempo;
int t = 215;

void inicio(){
    clear_keybuf();
    readkey();
    clear_to_color( buffer, makecol( 0, 0, 0));
    t = 215;
    for (int i = 0; i < 216; i++){
        for(int j = 0; j < 64; j++){
            mapa[i][j] = mapa_aux[i][j];
        }
    }
}

int menu(){
    textout_ex(screen, font, "Labirint Escape", SCREEN_H/2, (SCREEN_W/2)-230, makecol(255,255,255), makecol(0,0,0));
    textout_ex(screen, font, "1 - Facil", SCREEN_H/2, (SCREEN_W/2)-180, makecol(255,255,255), makecol(0,0,0));
    textout_ex(screen, font, "2 - Medio", SCREEN_H/2, (SCREEN_W/2)-160, makecol(255,255,255), makecol(0,0,0));
    textout_ex(screen, font, "3 - Dificil", SCREEN_H/2, (SCREEN_W/2)-140, makecol(255,255,255), makecol(0,0,0));
    textout_ex(screen, font, "4 - Lendario", SCREEN_H/2, (SCREEN_W/2)-120, makecol(255,255,255), makecol(0,0,0));
    clear_keybuf();
    if((readkey() & 0xFF) == '1'){
        tempo = 1000;
    } else if((readkey() & 0xFF) == '2'){
        tempo = 800;
    } else if((readkey() & 0xFF) == '3'){
        tempo = 500;
    } else if((readkey() & 0xFF) == '4'){
        tempo = 300;
    }
    return tempo;
}

void desenha(){
    acquire_screen();
    for (int i = 0; i < 216; i++){ // Desenhando o mapa 0=chão 1=parede 2=jogador 3=fogo
        for(int j = 0; j < 64; j++){
            if(mapa[i][j] == 1){rectfill( buffer, j*10, i*10, j*10 + 10, i*10 + 10, makecol ( 64, 0, 0));} //Desenhando as paredes
            else if(mapa[i][j] == 0){rectfill( buffer, j*10, i*10, j*10 + 10, i*10 + 10, makecol ( 0, 255, 0));}//( 128, 64, 64));}  Desenhando o chão
            else if(mapa[i][j] == 2){rectfill( buffer, j*10, i*10, j*10 + 10, i*10 + 10, makecol ( 0, 0, 255));} //Desenhando a bolinha
            else if(mapa[i][j] == 3){rectfill( buffer, j*10, i*10, j*10 + 10, i*10 + 10, makecol ( 255, 0, 0 ));} //Desenhando o fogo
        }
    }

    for (int i = 0; i < 216; i++){  //For para o mapa acompanhar o jogador
        for(int j = 0; j < 64; j++){
            if(mapa[i][j] == 2){
                if(i <= 48){y = 0;}
                else if(i <= 96 ){y = -480;}
                else if(i <= 144){y = -960;}
                else if(i <= 174){y = - 1440;}
                else if(i > 174){y = -1680;}
            }
        }
    }
    draw_sprite(screen, buffer, 0, y); //Desenha o buffer na tela
    release_screen();
}

void derrota(){
    textout_ex(screen, font, "Voce perdeu! Pontos:", (SCREEN_H/2)-40, SCREEN_W/2, makecol(255,255,255), makecol(0,0,0));
    textprintf_centre_ex(screen, font, (SCREEN_H/2)+140 , SCREEN_W/2, makecol( 0, 0, 0), -1, "%d", pontos);
    inicio();
}

void fogo(){
    for(int j =0; j < 64; j++){
        mapa[t][j] = 3;
    }
    t--;
    for(int j = 0; j < 64; j++){ // Condição de derrota - Se o fogo chegar na bolinha, o usuario perde.
        if(mapa[t][j] == 2){
            derrota();
        }
    }
}

void movimento(){

    if(key[KEY_UP]){
        for (int i = 0; i < 216; i++){
            for(int j = 0; j < 64; j++){
                while(mapa[i][j] == 2 && mapa[i-1][j] != 1){ //Enquanto não tiver parede na posição de cima
                    mapa[i][j] = 0;                          //a bolinha vai andar pra  cima
                    mapa[i-1][j] = 2;
                    i--;
                }
            }
        }
    }
    else if( key[KEY_DOWN]){
        for (int i = 0; i < 216; i++){
            for(int j = 0; j < 64; j++){
                while(mapa[i][j] == 2 && mapa[i+1][j] != 1){ //Enquanto não tiver parede na posição de baixo
                    if(mapa[i+1][j] == 3){ derrota();}else{
                    mapa[i][j] = 0;
                    mapa[i+1][j] = 2;
                    i++;
                    }
                }
            }
        }
    }
    else if( key[KEY_LEFT]){
        for (int i = 0; i < 216; i++){
            for(int j = 0; j < 64; j++){
                while(mapa[i][j] == 2 && mapa[i][j-1] != 1){ //Enquanto não tiver parede na posição da esquerda
                    mapa[i][j] = 0;                          //a bolinha vai andar pra esquerda
                    mapa[i][j-1] = 2;
                    j--;
                }
            }
        }
    }
    else if( key[KEY_RIGHT]){
        for (int i = 0; i < 216; i++){
            for(int j = 0; j < 64; j++){
                while(mapa[i][j] == 2 && mapa[i][j+1] != 1){ //Enquanto não tiver parede na posiçã da direita
                    mapa[i][j] = 0;                          //a bolinha vai andar pra direita
                    mapa[i][j+1] = 2;
                    j++;
                }
            }
        }
    }
}

void vitoria(){
    for (int i = 0; i < 216; i++){
        for(int j = 0; j < 64; j++){
            if(mapa[i][j] == 2){    //Teste para ver se jogador chegou ao topo
                if(i == 1){
                    textout_ex( screen, font, "Voce ganhou! ", 320, 240, makecol( 255, 0, 0), makecol( 0, 0, 0));
                    inicio();
                }
            }
        }
    }
}

void pontuacao(){
    for (int i = 0; i < 216; i++){
        for(int j = 0; j < 64; j++){
            if(mapa[i][j] == 2){
                pontos = 2070 - i*10;
                textprintf_centre_ex(screen, font, 30, 0, makecol( 255, 0, 0), -1, "%d", pontos);
            }
        }
    }
}

int main(){

    allegro_init();
    install_keyboard();
    install_timer();
    set_color_depth(16);
    set_gfx_mode( GFX_AUTODETECT_WINDOWED, 640, 480, 0, 0);

    buffer = create_bitmap( 640, 2160);
    menu();

    while( !key[KEY_ESC]){
        vitoria();
        pontuacao();
        clear_bitmap(buffer);
        desenha();
        movimento();
        install_int_ex(fogo,MSEC_TO_TIMER(tempo));
    }
    return 0;
}
END_OF_MAIN();
`