# Simple description de mon header filou et de ses effets :
J'ai fait un simple header en C où les fonction portant le nom de chat font un *printf* avec une phrase ou une référence (que je trouve) rigolote. Pour l'instant j'ai quatres noms de chat dedans mais y'a des chances que j'en rajoutte par la suite :
1. FILOU
2. ECHO7
3. GUPPY
4. ZENIT

Voici le header :
```C
#ifndef FILOU_H
#define FILOU_H

#include <stdio.h>

static inline void FILOU(void) {puts("Miaou");}
static inline void ECHO7(void) {puts("MAOW");}
static inline void GUPPY(void) {puts("Louez soit le saint Guppy!");}
static inline void ZENIT(void) {puts("Zenit");}

#endif
```
Voilà donc c'est simplement un test à la con pour voir comment peux fonctionner un header en C (mais j'imagine qu'en C++ ça doit être la même chose ou du moin assez proche). Et par conséquant dans le fichier en .c ça donne :
```C
#include "filou.h"

int main(void)
    {
        FILOU;/*Should display Miaou*/
        ECHO7;/*Should display MAOW*/
        GUPPY;/*Shoudl display Louez soit le saint Guppy!*/
        ZENIT;/*Should display Zenit*/

        return 0;
    }
```
Alors évidemment d'un point de vue pratique c'est loin d'être utile, crée un header juste pour remplacer un *printf* ça fait beaucoup.
