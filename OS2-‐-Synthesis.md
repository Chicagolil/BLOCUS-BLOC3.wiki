# Attention, les images n'ont pas bien chargées ici, donc je recommande de télécharger ce pdf pour étudier en toute sérénité 

[Ok bienvenue dans les révisions de OS 2.pdf](https://github.com/user-attachments/files/22038980/Ok.bienvenue.dans.les.revisions.de.OS.2.pdf)

## lien utiles : 
**Questions d'examens**: 
https://docs.google.com/document/d/1v65NlFNNHAoVokL9Dp_si5T3EkoqhFLP5fJm9zTMW54/edit?tab=t.0#heading=h.elo75c2apfxe

**Mes conv avec ChatGpt** : 
https://chatgpt.com/c/7f6f4de3-4e06-4f7c-b32d-0c7b2320e6ca

https://chatgpt.com/c/68a73bcf-713c-8325-8e1c-93cd1628dae6

dernier doc qui montre les pseudo code des algoritmes de OS2 : 


[algos cours.pdf](https://github.com/user-attachments/files/22039012/algos.cours.pdf)



donc on va pas aller se balader dans le syllabus du cours il est tout simplement illisible ça c'est une certitude 
Donc on va ensemble étudier avec la so called technique de léon, l'intégration par métaphore et on va passer ensemble sur toutes les questions qu'on peut retrouver à l'examen
Zéééé partiii
J'ai déjà vu toute cette matière une fois déjà mais mémoire séléctive oblige, j'ai tout oublié, pas pratique ça
let's go

---

### Next question : Expliquer ce que c'est qu'un inode ? 

La représentation interne d'un fichier est représentée par un inode, c'est une structure de données utilisée par les file system linux. Il stocke les information d'un fichier ou répertoire comme (la taille du fichier, l'utilisateur propriétaire, droit d'accès dates de création/modification/accès), il contient aussi l'addresse sur le disque où se trouvent les blocs de données du fichier 
Il ne contient pas le nom du fichier 
c'est un inode par fichier 

METAPHORE 

inode = carton, sur le quelle est inscrit des informations sur ce qu'il y a dans le carton, mais le fichier en lui même est représenté par le contenu du carton  

si je fais ls -i sur une partition linux, j'aurai ça par exemple : 
ls -i
123456 document.txt
123457 photo.jpg

document.txt correspond à l'inode 123456.
Le système ne lit pas "document.txt" directement, il regarde le numéro d’inode qui lui dit :  
➡️ "OK, ce fichier est stocké aux blocs X, Y, Z du disque".

C’est aussi grâce aux inodes que **plusieurs noms de fichiers peuvent pointer vers le même contenu** (c’est ce qu’on appelle un **hard link**). Parce que ce sont juste plusieurs entrées de répertoire qui pointent vers le _même inode_.

explications : imagine un fichier.txt qui contient "bonjour"
ce fichier se voit attribuer un inode qui contient :
- taille = 8 octets, 
- blocs disque = [X,Y], etc.
on peut faire ça :
ln fichier1.txt fichier2.txt
ce qui fait que les deux fichiers ont le même inode, ils sont comme des fichiers quantiques l'un de l'autre, tu peux visuellement dans ton explorateur de fichiers les mettre à des endroits différents mais ils sont intrisèquement liés par leur inode commun, ce qui fait que modifier l'un, modifiera l'autre
Métaphore alternative :  
C’est comme si deux **rues différentes** menaient au même appartement.  
Que tu dises “je vais chez Paul par la rue A” ou “par la rue B”, tu finis **dans le même salon**.

---
### Next question : C'est quoi l'incore inode table ?

Comme on l'a vu tout les fichiers sur linux ont des inodes attribués de façon permanente
Mais quand on ouvre un fichier, l'OS ne va pas à chaque fois relire le disque 
donc linux charge l'inode dans la RAM, on appelle ça un in core inode 
donc la incore inode table est une table en mémoire qui garde tout les inode actifs, c'est qui sont fréquemment manipulés ainsi que ceux récemment ouverts 

Chaque entrée de l’**in-core inode table** correspond à un fichier ouvert ou récemment utilisé.
C'est une copie des inodes, donc un iquement la fiche technique des fichiers , le contenu lui est toujours bien dans le bloc disque 
Donc en RAM tu as :
- les métadonnées (taille, dates, droits, propriétaire, etc.)
- la liste (ou pointeurs) vers les blocs disque contenant les données
Mais **pas le contenu du fichier**.
Reprenons l’image de la bibliothèque :
- Tu copies sur ton bureau la **fiche descriptive** du livre (l’inode) → tu sais où le trouver, combien de pages il a, qui l’a emprunté. incore inode table 
- Mais si tu veux **lire le contenu du livre**, tu dois aller chercher le bouquin (les blocs disque).
- Et si tu comptes relire souvent ce bouquin, tu le laisses aussi sur ton bureau (c’est le **cache** des données).
- 
---
### Next question :Prochaine question, que ce que c'est la file Table ? 

la file table est une structure en mémoire ram du noyau (kernel space), c'est une table qui appartient au noyau et qui est partagée par tous les processus
Les processus utilisateurs (user space) n’y ont **pas accès directement** (sinon ce serait le chaos).
Ils passent par des appels système (`open()`, `read()`, `write()`, `close()`, …) qui demandent au noyau d’agir pour eux.
Cette table garde la trace de tout les fichiers actuellement ouverts par le système. 

chaque entrée de cette table contient  : 
- un pointeur vers l'incore inode du fichier 
- le mode d'accès ( lecture/ écriture/ lecture et écriture)
- un offset qui indique la position courante dans le fichier, plus l'offset est grand, plus on est loin dans le fichier 

METAFORT 
bibliothèque, on résume 
toutes les étagères ou sont stockés les livres = le disque dur, les blocs disques 
les inodes =  toutes les fiches descriptives des livres notamment leur emplacement dans les étagères 
l'incore inode table, une copie des fiches de livre qui sont actuellement consultées 

la file table = carnet qui stipule : 
- qui a ouvert quel livre
- comment il l'utilise M.O mode d'ouverture (il lit ou il écrit dans le livre, c'est ses livres il fait ce qu'il veut)
- à quelle page est ce qu'il en est ? offset 

Donc, un inode peut exister même si personne ne lit le fichier.  
Mais une entrée dans la **file table** existe **uniquement quand un fichier est ouvert**


Exemple pratique, addmettons je code ça : 

`open("fichier.txt", O_RDONLY)` je veux ouvrir le fichier en readOnly 
ques ce qui se passe 
1. on cherche l'inode du fichier
2. on vérifie si cet inode est déjà dans la incore inode table (sinon, il le charge)
3. on crée une entrée dans la file table qui pointe vers cet inode, on met le offset à 0 et le M.O à lecture
4. on associe cette entrée à un file descriptor que le processus utilisera (fd=3 par exemple)
!!! remarque importante 

La file table permet aussi que plusieurs processus partagent le même inode mais avec des contextes d'utilisations diffférents. 
EXEMPLE : deux processus ouvrent le même fichier, chacun à sa propre entrée dans la file table, (avec son propre offset, et son propre mode d'accès)
mais les deux pointent vers le même inode dans la incore inode table 



----
### Next question : qu'est ce que c'est que la/les user file descriptor table

je dis les parce que ici, on peut en avoir plusieurs, précicément une par processus actif, contrairement aux deux tables que l'on vient de voir qui sont uniques


alors elle est parfois aussi appelée la file descriptor table uniquement, ici ce sont des structures en mémoire qui sont dans l'espace utilisateur et gérée par le noyau quand même 

comme déjà dit, chaque processus à sa file descriptor table qui contient : 
- un liste d'indices numériques appelées File Descriptor 
- chacun de ses file Descriptor pointe vers une entrée de la file table 
on a 3 fd par défaut : 
`0` → stdin (entrée standard, clavier)
`1` → stdout (sortie standard, écran)
`2` → stderr (erreurs standard)

tout fichier ouvert par le processus reçoit un nouveau numéro (3,4,5,...)

META fort 
Dans un restaurant : 
Un client (processus) a une carte avec des numéros de tables à manger ( fd )
Mais chaque numéro de table ne dit pas directement ou est la table, il pointe vers une fiche de carnet du serveur ( la file table )
Et ce carnet du serveur, lui, dit : 'table 42' c'est telle salle, tel emplacement(inode+ blocs)

- **User File Descriptor Table** = petit répertoire local au processus → indices numériques.

- **File Table** (dans le noyau) = infos détaillées sur l’utilisation du fichier.

- **In-core inode table** = fiche technique du fichier en mémoire

Chaque processus a **sa propre User File Descriptor Table**.

Quand tu fais `open("fichier.txt")` :
    
    1. Le noyau crée une entrée dans la **file table**.
    
    2. Ton processus reçoit un numéro (fd = 3 par exemple).
    
    3. Dans ta User FD Table, l’entrée `3` pointe vers cette entrée dans la file table.


exemple de bout en bout avec un code en C 


#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main() {
    int fd1, fd2;

    // Ouvrir un fichier en lecture seule
    fd1 = open("fichier.txt", O_RDONLY);
    if (fd1 == -1) {
        perror("Erreur ouverture fichier.txt");
        return 1;
    }

    // Ouvrir un autre fichier en écriture
    fd2 = open("output.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd2 == -1) {
        perror("Erreur ouverture output.txt");
        close(fd1);
        return 1;
    }

    printf("Descripteur fichier 1 = %d\n", fd1);
    printf("Descripteur fichier 2 = %d\n", fd2);

    // Écrire un petit texte dans output.txt
    write(fd2, "Hello World\n", 12);

    // Fermer les fichiers
    close(fd1);
    close(fd2);

    return 0;
}


**open("fichier.txt", O_RDONLY)**

- Le noyau charge l’inode de `fichier.txt` en mémoire (si pas déjà présent).
    
- Il crée une entrée dans la **file table** (lecture seule, offset=0).
    
- Il renvoie un **fd** au processus (probablement `3`, car `0=stdin`, `1=stdout`, `2=stderr`).
- 
**open("output.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644)**

- Même logique : nouvelle entrée dans la file table (mode écriture, offset=0).
    
- Nouveau fd renvoyé (probablement `4`).


**User File Descriptor Table du processus après les open :**
fd=0 -> stdin
fd=1 -> stdout
fd=2 -> stder
fd=3 -> File Table Entry pour "fichier.txt"
fd=4 -> File Table Entry pour "output.txt"

**write(fd2, "Hello World\n", 12)**

- Le noyau regarde la User FD Table du processus :  
    → `fd=4` pointe vers une entrée de la file table.
    
- Cette entrée dit “c’est le fichier `output.txt`, mode écriture, offset=0”.
    
- Le noyau écrit les données dans les blocs disque correspondants et met à jour l’offset.

---
### Next question : ok question que je me pose, est ce que deux fd de deux file descriptor table différentes peuvent toutes les deux pointer vers la même entrée dans la file Table ?


avec ce qu'on a vu pour le moment, NON 
même si deux processus ouvrent tout les deux le même fichier, le noyau va quand même créer deux entrée dans la File table mais attention, ces deux entrées la vont quand même pointer vers le même inode chargé en mémoire dans la incore inode table 

CAS particulier, on voit quand même dans le schéma du cours que deux FD de deux UFDT pointent vers la même entrée dans la FT, comment ça se fait ? 
réponse héritage avec fork, on va voir en détails ce que c'est que le fork plus tard mais pour le moment il faut sacher que quand un processus fais un fork (), il hérite de la même UFDT du père ce qui veut dire que : 
- Les fd du père et du fils pointent vers les **mêmes entrées de la file table**.

- Donc ils partagent aussi l’**offset** (si le père lit 100 octets, le fils commencera à lire après ces 100 octets).
- 
un peu plus d'explications sur les 3 premiers FD d'une UFDT 
- `0` = **stdin** (standard input → entrée standard)
- `1` = **stdout** (standard output → sortie standard)
- `2` = **stderr** (standard error → sortie erreurs)

Ces trois fd existent par défaut, car quasiment tous les processus ont besoin de communiquer avec quelque chose (utilisateur, fichier, terminal, etc.).
## A quoi ça sert ?

- **stdin (0)** : permet de **lire** des données.  
    → Par défaut, connecté au **clavier** ou à l’entrée du terminal.
    
- **stdout (1)** : permet d’**écrire** des résultats.  
    → Par défaut, connecté à l’**écran** du terminal.
    
- **stderr (2)** : permet d’**écrire** les messages d’erreur.  
    → Par défaut, lui aussi connecté au terminal, mais séparé de `stdout` (utile pour redirection).

Si ton programme fait `read(0, ...)`, il lit depuis stdin (le clavier).  
Si ton programme fait `write(1, ...)`, il écrit à l’écran.  
Si ton programme fait `write(2, ...)`, il écrit à l’écran mais comme erreur.

---
## Next question : C'est quoi le noyau

Le **noyau** est la **partie centrale du système d’exploitation** (Linux, Windows, macOS, etc.).  
C’est un programme spécial qui tourne en permanence et qui :

- gère le matériel (processeur, mémoire, disque, réseau, etc.)
    
- gère les processus (création, planification, destruction)
    
- gère les fichiers et systèmes de fichiers
    
- gère la communication entre programmes et périphériques
    

👉 Sans noyau, tu n’as pas de lien entre ton matériel et tes applications.


## 2. Vulgarisation avec une métaphore

Imagine un **théâtre** 🎭 :

- Les **acteurs** = tes programmes (navigateur, éditeur de texte, etc.).
    
- Le **décor et les accessoires** = le matériel (RAM, CPU, disque…).
    
- Le **régisseur** = le noyau.
    

Le régisseur ne joue pas la pièce lui-même, mais :

- il gère les projecteurs (périphériques),
    
- il donne la parole à un acteur à la fois (ordonnancement des processus),
    
- il s’assure que les acteurs ne se marchent pas dessus (protection mémoire, permissions).


Dans un système Linux :

- Le noyau tourne en **mode noyau (kernel mode)**, avec **tous les privilèges**.
    
- Tes programmes tournent en **mode utilisateur (user mode)**, avec des droits restreints.
    

👉 Communication entre les deux :

- Quand ton programme veut accéder au matériel (ex : lire un fichier), il ne le fait **pas directement**.
    
- Il demande au noyau via un **appel système** (`read()`, `write()`, `open()`, etc.).
    
- Le noyau vérifie, exécute l’opération, et renvoie le résultat.
--- 
### Next Question : C'est quoi le file system ? 


Le file system/ système de fichier est une méthode d'organisation et de gestion des fichiers sur un support de stockage 

on te donne 1 To de SSD et le fileSystem va venir définir comment tout ça est utilisé 

il définit : 
- **Comment les fichiers sont stockés physiquement** (blocs, inodes, tables).
    
- **Comment on les nomme et organise** (répertoires, arborescence).
    
- **Comment on y accède** (permissions, liens, etc.).

C'est les règles qui permettent à un système de fichier de tenir debout et donner du sens au 0 et 1 stockées 

META fort 

Imagine une **bibliothèque** 📚 :

- Les **livres** = fichiers.
    
- Les **étagères et classeurs** = répertoires.
    
- Les **fiches de catalogue (inodes)** = décrivent où trouver le livre, qui peut l’emprunter, combien de pages il a, etc.
    
- Le **règlement de la bibliothèque** = le file system, qui dit comment on range, emprunte et consulte les livres.
### Un file system inclut :

1. **Structure logique** (ce que tu vois en tant qu’utilisateur)
    
    - Arborescence avec dossiers et fichiers
        
    - Noms, extensions, chemins (`/home/user/doc.txt`)
        
2. **Structure physique** (ce que gère le noyau)
    
    - Inodes (métadonnées)
        
    - Blocs de données sur disque
        
    - Tables d’allocation pour suivre l’espace libre/occupé!
- ![[Pasted image 20250821193710.png]]

voici un exemple de file system, ext2/ext3/ext4 sous linux 

Ça explique **comment est structuré un système de fichiers sur disque**.

### Boot Block

- Contient le **code pour démarrer l’OS** (bootloader).
    
- Sur un disque dur, c’est souvent le tout premier secteur (Master Boot Record).
    
- Pas directement lié aux fichiers, mais essentiel pour lancer la machine.

Métaphore : c’est comme la **clé de contact** d’une voiture → sans ça, tu ne démarres rien.
### Super Block

- Contient les **métadonnées globales** du système de fichiers.
    
- Infos stockées :
    
    - Taille totale du FS
        
    - Nombre total d’inodes et de blocs
        
    - Nombre d’inodes/blocs libres
        
    - Identifiant du FS (ext4, etc.)
        
    - État du FS (monté, démonté proprement, etc.)

 c’est la **carte d’identité** de la bibliothèque → combien d’étagères, combien de livres max, état général.
### Inode List

- C’est la **table des inodes**.
    
- Chaque inode décrit **un fichier ou répertoire** (taille, propriétaire, permissions, pointeurs vers blocs de données).
    
- Quand tu crées un fichier, le système réserve un **inode dans cette table**.

 Métaphore : ce sont les **fiches du catalogue** de la bibliothèque.
### Data Blocks

- Les **blocs de données réelles** où est stocké le contenu des fichiers.
    
- Chaque bloc appartient à **un seul fichier** (pas de partage).
    
- Les inodes pointent vers ces blocs pour dire : “le contenu de ce fichier se trouve ici, ici, et ici…”.
- 
Métaphore : ce sont les **rayons avec les livres eux-mêmes**.

## Comment ça marche ensemble ?

Prenons un fichier `notes.txt` :

1. Le **répertoire** associe le nom `"notes.txt"` à un **inode n°42**.
    
2. Dans la **Inode List**, l’inode 42 dit :
    
    - Taille = 1 Ko
        
    - Blocs utilisés = [201, 202]
        
    - Permissions = lecture/écriture
        
3. Les **blocs 201 et 202 dans Data Blocks** contiennent réellement le texte de `notes.txt`.
    
4. Le **Super Block** garde la vision d’ensemble (il sait qu’il reste, par exemple, 800 inodes libres et 10 000 blocs de données libres).

--- 
### Next question : Est ce que le File Table, les User File descriptor table, et incore inode table font partie du file system ?

Rappel en vite : le file system = la partie logique et structurelle qui définit comment les fichiers sont organisés sur le disque 

Exemple : ext4, XFS (comme en admin ta vuuu)
Il inclut : superblock, inodes sur disque, data blocks, et boot block.

alors que les Tables en mémoires (FT, UFDT, IIT) sont des structure de données du noyeau pour gérer l'accès aux fichiers pendant l'execution

donc ça veut dire que: 
le file system = côté disque (permanent, structure du stockage )
les tables = côté noyau / kernel space (temporaire, RAM, c'est pour manipuler ce stockage)

En détail (c'est aussi encore un rappel)
UFDT, c'est une structure par processus dans l'espace utilsateur( mais gérée par le noyau)
elle fait le lien entre les fd et la file table 
but : donner aux processus un moyen simple d'accéder aux fichiers ouverts 
donc non elle ne fait pas partie du file system
**gestion des processus par le noyau**

FIle table , stucture dans le kernel space 
contient des infos dynamiqeus sur comment le fichier est utilsé (MO, offset, PTR inode)
ne fait pas partie du file system non plus )= gestion des fichiers ouverts par le noyau 

incore inode table 
copie en mémoire des inodes stockés sur le disque dans le file system. 
ici, il y a un lien direct entre les inodes sur le disque (inode list du file system) et leur copie sur la ram (ces copies appartiennent cepandant au noyau qui s'en sert comme cache)
on dit alors que c'est une représentation en RAM du file system

DONC pour résumer ces tables là sont des structures qui gèrent l'utilisation du file system

--- 

### Next question : Expliquer la lecture asynchrone

Lire un fichier, ça peut prendre du temps on est bien d'accord la dessus,
donc comment on pourrait faire pour en gagner, c'est simple vous allez me dire, 
un processus va demander des données ma va continuer à effectuer sa tâche sans attendre forcément les données

METAPHORE, 

synchrone = je suis au bar et je commande une boisson, j'attend la boisson avant de retourner rigoler avec les copains
asynchrone, je sui au bar et je commande une boisson , je retourne rigoler avec les copains et je reviens chercher la boisson uniquement quand elle est prête 

exemple en linux avec : 

read(fd, buffer, size);

ici , on attend d'executer la suite, pcq tant que size octets n'a pas été lu, on ne fait rien 

asynchrone : 
Tu déclenches la lecture, puis le noyau te **notifie** quand les données sont prêtes (signal, callback, file d’attente d’événements).

on va la gestion des signaux plus tard 

Une fois que la lecture est terminée, le programme est notifié de diverses manières, par exemple :
Callback : Une fonction de rappel est appelée pour traiter les données une fois qu'elles sont disponibles.
Signal ou événement : Un signal ou un événement est déclenché pour indiquer que la lecture est terminée.
Futur ou promesse (Future/Promise) : Un mécanisme de synchronisation est utilisé pour récupérer les données lorsque l'opération est terminée.
Traitement des données :
Une fois que le programme est informé que la lecture est terminée, il peut accéder aux données lues et les traiter.

voilàààà 

bah enfaite non mon loulou, chat gpt est carrément stupide 

on parle ici du principe read ahead, si on veut lire un big document sur disque, on sait qu'il est découpé en blocs, en lecture normale, on lirait le document séquentiellement le 1, puis 2, puis 3
mais le noyau il est pas con, si on lit le 0, puis le 1, il sait que probablement on va demander le 2 ensuite, donc que va-t-il faire ? 
il va anticiper en lisant à l'avance les blocs suivants, pour qu'ils soient déjà en mémoire quand le processus en aura besoin 

C'est ça la lecture asynchrone → le système de fichiers **prend l’initiative** d’aller chercher plus que ce qu’on a explicitement demandé, pour gagner du temps

## Différence clé par rapport à la lecture synchrone

- **Synchrone** : ton programme demande → le noyau lit sur disque → ton programme attend → résultat.
    
- **Asynchrone avec read ahead** : ton programme demande → le noyau lit le bloc demandé **et aussi les suivants** → ton programme n’attend plus quand il les réclamera.

META PHORE 

C’est comme si au resto tu commandes une entrée et un plat, et le serveur commence à préparer aussi ton plat sans que tu l’aies encore terminé le plat.

--- 

### Next Question : C'est quoi la table des processus ? 

allons allons, comme les autres tables vues plus haut, c'est une structure que le noyau maintien en mémoire pour suivre tous les processus actifs et zombies dans le système

Càd que chaque entrée de cette table correspond à un processsus et contient toutes les infos nécessaire pour que le noyau puisse le gérer correctement 

META fort 

Imagine un hopital : 
- chaque patient (processus) a un dossier médicale dans un grand registre central 
- Ce dossier indique : son identité, son état, son médecin responsable, ses traitements en cours, etc... 
- Même si un patient meurt (zombie) , son dossier reste ouvert tant que le médecin n'a pas signé le certificat de décès
ce registre = la table des processus 

voilà les informations que contient la table des processus
- **PID** (Process ID)
- **PPID** (Parent Process ID)
- **UID/GID** (utilisateur et groupe propriétaire)
- **État du processus** :
    - running (en cours)
    - sleeping (en attente)
    - stopped (suspendu)
    - zombie (terminé mais pas “récolté”)
- **Priorité / scheduling info** (ordre d’exécution, quantum CPU)
- **Pointeur vers la table des fichiers ouverts (UFDT)**
- **Espace mémoire associé** (pointeurs vers les segments code/données/heap/stack)
- **Compteurs CPU** (temps utilisé en user mode et kernel mode)

## Où est stockée cette table ?

- En **RAM**, dans l’espace noyau (kernel space).
- Chaque processus a son entrée dans cette table.
- Quand un processus se termine correctement, son entrée est supprimée.
- Quand il devient zombie → son entrée reste tant que le parent n’a pas fait `wait()`.

--- 
### Next Question, c'est quoi un processus zombie ? 

Un processus zombie est un processus qui a fini de s'executer mais qui reste présent dans la table des processus car son parent n'a pas encore récupéré son code de retour (exit status)
 Cela se produit lorsque le processus parent n'a pas encore lu le code de retour (ou état de sortie) du processus enfant terminé.
Ce processus est mort, mais son acte de décès n'a pas été enregistré 
il reste donc une entrée fantôme dans la table des processus

META fort 

Imagine un employé dans une entreprise :
- Il a fini son contrat (processus terminé).
- Mais tant que les RH (le processus parent) n’ont pas récupéré ses papiers de fin de contrat (exit status), son nom reste encore dans la base de données du personnel.
- C’est un **employé zombie** : il ne travaille plus, mais il occupe une ligne dans le fichier des employés.

Comment ça peut arriver ? 

Normalement quand un processus fils à fini (exit()), il envoie un signal (SIGCHILD) à son parent
Le noyau conserve :
- son **PID**,
- son **exit status**,
- quelques métadonnées.
Tant que le parent n’appelle pas `wait()` ou `waitpid()` pour lire cet exit status, l’entrée reste dans la table des processus → **zombie**.

Ce n’est **pas un processus actif** :
- il n’occupe plus de CPU,
- il n’a plus de mémoire allouée,
- mais il garde un **PID réservé**.
## Pourquoi c’est un problème ?

Un ou deux zombies → pas grave.  
Mais si le parent **ne fait jamais de wait()**, les zombies s’accumulent et finissent par saturer la table des processus (limite de PID).

👉 Dans ce cas, plus aucun nouveau processus ne peut être créé → système bloqué.


**Cycle de vie normal d'un processus** :

- Lorsqu'un processus termine son exécution, il devient un processus **zombie** temporairement. Cela signifie qu'il a terminé son exécution, mais le système conserve encore certaines informations à son sujet dans la table des processus, notamment son **PID** (Process ID) et son code de retour.
    
- Cette information est conservée pour que le **processus parent** puisse la récupérer (à l'aide d'un appel système comme `wait()` ou `waitpid()`).

**Nettoyage du processus zombie** :

- Une fois que le processus parent appelle `wait()` ou `waitpid()` pour récupérer le code de retour du processus zombie, le système d'exploitation peut nettoyer l'entrée du processus dans la table des processus. À ce moment-là, le processus zombie est complètement supprimé du système.
- 
**Pourquoi un processus zombie est problématique** :

- Les processus zombies ne consomment pas de ressources CPU ou mémoire significatives, mais ils occupent une entrée dans la table des processus.
    
- Si de nombreux processus zombies s'accumulent (par exemple, si le processus parent ne fait jamais de `wait()`), cela peut épuiser les entrées disponibles dans la table des processus, empêchant ainsi la création de nouveaux processus.

### Comment gérer les processus zombies :

- **Appel à `wait()` ou `waitpid()`** : Le parent doit appeler l'une de ces fonctions pour récupérer le code de retour du processus enfant une fois qu'il a terminé. Cela permet au système d'éliminer le processus zombie.
    
- **Orphelins et processus init** : Si le parent d'un processus zombie meurt avant de nettoyer le zombie, le processus `init` (PID 1 sur les systèmes Unix/Linux) hérite de ce processus zombie et se charge de le nettoyer.

## Rôle du processus `init` (PID 1)

- Le noyau ne peut pas laisser un processus sans parent (chaque processus doit avoir un parent).
    
- Donc, si un parent meurt, tous ses enfants **orphelins** (même zombies) sont automatiquement **réassignés** au processus `init` (PID 1).
    
- Et `init` (ou son équivalent moderne, comme `systemd`) fait toujours le ménage → il appelle `wait()` sur ses enfants zombies pour les faire disparaître.
    

👉 En gros : **init est la “nounou universelle”** qui récupère tous les enfants abandonnés et les enterre correctement.
## 5. Métaphore 🧸

- Imagine une école.
    
- Chaque enfant (processus) a un parent (processus père).
    
- Si un enfant meurt (zombie), son parent doit signer les papiers (wait).
    
- Mais si le parent meurt avant d’avoir signé → la direction de l’école (init) récupère le dossier et signe à sa place pour clôturer l’histoire.
---
### Next Question : c'est quoi un répertoire ?

On a dit tout à l'heure que les fichiers avaient des inodes assignées mais que ces inodes ne contenaient pas le nom du fichier

C'est le répértoire dans le quel le fichier se trouve que le nom est 
le répertoire ce n'est rien d'autre qu'un **fichier spécial du système de fichiers** qui sert à organiser et référencer d’autres fichiers

Donc, contrairement à ce qu’on croit :
- Un répertoire ne “contient” pas vraiment les fichiers.
- Il contient seulement une **liste de noms et de pointeurs** vers les inodes correspondants.
-
Imagine un **catalogue de bibliothèque** :
- Chaque page (répertoire) contient une liste :
    
    - _“Livre A” → fiche #12_
        
    - _“Livre B” → fiche #27_
        
- Les fiches (#12, #27, etc.) sont les **inodes**, qui disent où se trouvent les livres (les blocs de données).
Le répertoire est donc **un annuaire**, pas l’endroit où sont stockés les livres eux-mêmes.

Un **répertoire** est un fichier spécial qui contient **la liste des noms de fichiers/répertoires et les inodes correspondants**.  
C’est la **colle** qui relie les noms aux données réelles stockées sur le disque.
## Approfondissement technique

- Un répertoire est un **fichier particulier**, mais son contenu n’est pas du texte lisible :
    
    - C’est une **liste d’entrées** de la forme :
        
        `[ Nom du fichier ] -> [ Numéro d’inode ]`
        
- Exemple concret dans un répertoire :
    
    `"notes.txt" -> inode 1234 
    `"photo.jpg" -> inode 5678 
    `"docs"  -> inode 9012`
    
- Quand tu tapes `ls`, le noyau parcourt cette liste et va chercher les infos dans les inodes.

---

### Next Question : c'est quoi un fork en UNIX ? 

En unix, c'est un appel système qui permet de créer un nouveau processus en dupliquant un processus existant

Lorsqu'un processus appelle la fonction `fork()`, le système crée un **nouveau processus**, appelé **processus enfant**. Ce processus est une copie quasi-exacte du processus parent qui a exécuté le `fork()`.

**Caractéristiques du processus enfant :**

- Le processus enfant reçoit une copie de l'espace mémoire du processus parent, y compris le code, les variables, et les descripteurs de fichiers. Cela signifie que, juste après le fork, parent et enfant sont quasiment identiques, sauf pour quelques détails.
- 
La principale différence entre le processus parent et le processus enfant est la valeur de retour de la fonction `fork()` :

- Dans le **processus parent**, `fork()` retourne l'**identifiant du processus enfant** (un entier positif).
    
- Dans le **processus enfant**, `fork()` retourne `0`.


**Exécution indépendante :**

- Après le fork, les processus parent et enfant s'exécutent indépendamment. Ils peuvent continuer à exécuter le même code ou bifurquer en exécutant des chemins de code différents en fonction de la valeur de retour de `fork()`.


**Utilisation courante :**
- Le fork est souvent utilisé pour créer des processus qui effectuent des tâches en parallèle. Par exemple, un serveur peut utiliser `fork()` pour gérer plusieurs connexions de clients simultanément, chaque connexion étant gérée par un processus enfant distinct.
- Juste après un `fork()`, il est courant que le processus enfant appelle une autre fonction, comme `exec()`, pour remplacer son code par celui d'un programme différent. Cela permet au parent de continuer son travail original tandis que l'enfant exécute une tâche différente.
- 
Exemple de code qui fait un fork : 
#include <stdio.h>
#include <unistd.h>

int main() {
    printf("Avant fork\n");

    int pid = fork();

    if (pid == 0) {
        printf("Fils : je continue après le fork\n");
    } else {
        printf("Parent : je continue après le fork\n");
    }

    printf("Fin du programme (PID=%d)\n", getpid());
    return 0;
}
### Ce qui se passe vraiment :

- Le **parent** appelle `fork()` → le noyau crée un fils.
    
- Ensuite :
    
    - Le **parent** continue à exécuter à la ligne **après le fork()**.
        
    - Le **fils** commence aussi à exécuter à la ligne **après le fork()**.

Avant fork
Parent : je continue après le fork
Fin du programme (PID=1234)
Fils : je continue après le fork
Fin du programme (PID=1235)


## Métaphore

Imagine un film 🎥 :

- À la minute 15, le personnage se **clône** (fork).
- Les deux personnages continuent **le même script** à partir de la minute 16.
- Mais ils n’exécutent pas à nouveau la scène du clonage → ça n’arrive qu’une fois, au moment du fork.

Exemple de code problématique qui crée des enfants à l'infini 
on appelle ça une fork bomb 
## Exemple en C (version minimaliste)

#include <unistd.h>

int main() {
    while(1) {
        fork();
    }
    return 0;
}
👉 Ici :

- Le parent fait un `fork()`.
    
- Le fils continue aussi la boucle infinie et fait un `fork()`.
    
- Chaque nouveau processus continue la boucle et crée d’autres processus.
    
- Résultat : **arborescence infinie** de processus → CPU et mémoire explosent → machine gelée.

- Chaque nouveau processus occupe une **entrée dans la table des processus**.
    
- La table des processus est limitée → quand elle est saturée, plus aucun processus ne peut être lancé (même pas `kill`).
    
- La machine devient inutilisable → souvent seul un redémarrage dur (`reboot` ou power off) sauve la situation.

Exemple de fork commun 

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    pid_t pid;

    // On crée un processus fils
    pid = fork();

    if (pid < 0) {
        // Erreur lors du fork
        perror("fork échoué");
        exit(1);
    }

    if (pid == 0) {
        // ----- Code exécuté par le fils -----
        printf("Fils : je vais exécuter 'ls -l'\n");

        // Commande à exécuter
        char *args[] = {"ls", "-l", NULL};

        // Remplacer le code du fils par "ls -l"
        execvp(args[0], args);

        // Si exec échoue :
        perror("execvp échoué");
        exit(1);
    } else {
        // ----- Code exécuté par le parent -----
        int status;
        printf("Parent : j’attends que le fils (PID=%d) se termine\n", pid);

        // Attente de la fin du fils
        waitpid(pid, &status, 0);

        if (WIFEXITED(status)) {
            printf("Parent : le fils a terminé avec code %d\n", WEXITSTATUS(status));
        } else {
            printf("Parent : le fils s’est terminé anormalement\n");
        }
    }

    return 0;
}

## 🔎 Explication

- `fork()` crée un fils.
    
- Dans le **fils** (`pid == 0`) :
    
    - On utilise `execvp()` pour exécuter le programme `ls -l`.
        
    - Après `execvp()`, le code du fils est remplacé → il **n’exécute plus** le reste du `main`.
        
- Dans le **parent** (`pid > 0`) :
    
    - On appelle `waitpid()` pour attendre la fin du fils.
        
    - On récupère son **code retour** (utile pour savoir si ça a marché).
---
### Next Question : Explication de ce schéma 
![[Pasted image 20250822125729.png]]

pour la faire simple, c'est une vue au microscope de ce que c'est qu'un inode, plus précisément de comment les pointeurs fonctionnent
Les pointeurs c'est les trucs qui te disent ou aller chercher les données du fichier référencé par cette inode 

les pointeurs pointent vers des blocs de données 
plus un fichier est gros, plus on va avoir besoin de pointeurs parce y aura bcp de blocs de données 

donc a gauche en pointillé, on a les metadonnées du fichier mais bon ça on coco et à droite on a une structure hierarchique de pointeurs 

#### Premièrement on va avoir les direct pointeurs 
On en a 10, ces pointeurs là contiennent directement l'addresse du bloc de données sur disque on sont stockées les données du fichier. 
avec un petit fichier ces 10 pointeurs là peuvent faire l'affaire
Par exemple, "direct 0" pointe directement vers le premier bloc de données du fichier, "direct 1" vers le deuxième, et ainsi de suite jusqu'à "direct 9".
#### Puis on va avoir le Single indirect

quand le fichier est trop volumineux , on passe un étage en dessous avec le single indirect pointeur, ce pointeur ne pointe pas vers un bloc de données mais vers un bloc de données contenant d'autres pointeurs, et donc chaque pointeur dans ce bloc pointant à son tour vers un bloc de données. on économise donc de la place dans l'inode

#### Puis on va avoir le Double indirect

si ça ne suffit pas on passe encore un étage en dessous avec le double indirect pointeur qui lui pointe vers une table de single indirect pointeur et chaque single indirect pointe à son tour vers des tables de pointeurs classique, qui eux seulement pointent vers les blocs de données 

#### Pour finir on va avoir le Triple indirect

C'est encore un étage en dessous, et là on est carrément dans l'abuse 
Le triple indirect pointe vers une table de double indirect
chaque double indirect point vers une table de single indirect 
et chaque single indirect pointe vers une table de pointeurs qui eux seulement pointent vers des blocs de données 


tu t'en doutes mais plus on descend dans la hiérarchie plus le fait d'aller chercher des données prend du temps

faisons juste un exemple pour se représenter un peu la chose, je prends des chiffres arbitraires , on va compter le nombre de pointeurs qu'un inode possède ensemble 

direct  = 10 pointeurs 
S.I = pointe vers une bloc de 10 pointeurs aussi (pas fou)
D.I = pointe vers une bloc de 10 S.I qui pointent vers un bloc de 10 pointeurs chacun (100 pointeurs)
T.I = pointe vers 10 D.I qui pointent chacune vers 10 S.I qui pointe chacune vers 10 pointeurs (1000 pointeurs)

## Dans la vraie vie (exemple avec blocs de 4 Ko et adresses de 4 octets)

- Dans **1 bloc indirect**, on ne stocke pas 10 adresses, mais **4096 / 4 = 1024 adresses**.
    

Donc :

- **12 directs** → 12 blocs (≈ 48 Ko).
    
- **1 SI** → 1024 blocs (≈ 4 Mo).
    
- **1 DI** → 1024 × 1024 blocs (≈ 4 Go).
    
- **1 TI** → 1024³ blocs (≈ 4 To).
    

👉 Du coup, avec seulement **1 pointeur SI, 1 DI et 1 TI**, on peut adresser des fichiers énormes.

---
### Next Question : Explication de ce schéma maggle 
![[Pasted image 20250822142700.png]]

ça fait suite à ce qu'on vient d'expliquer sur les inodes, parce que cet algoritme sert à passer des inodes et ses pointeurs au bloc réel sur le disque 

en réalité quand on lit un fichier on ne dit pas : 
lis le bloc disque n° 12345 
mais on dis plutôt : 
Lis à l'offset 6000 bytes dans mon fichier (ce qui paraît logique avec les entrées qu'on a dans la File Table)

donc c'est ici que cet algoritme que l'on appelle BMAP intervient il est là pour traduire un offset en bytes = vers un N° de bloc logique du fichier = vers un N° de bloc physique du du disque 
_« Donne-moi l’adresse du bloc disque où se trouve le morceau de fichier correspondant à tel offset en bytes »_.

voilà ce que fait l'algogo : 

**Entrées** :
- inode (le fichier),
- offset en bytes (où on veut lire/écrire).
**Calcul du bloc logique** :
- Ex : offset = 6000 bytes, taille bloc = 1024 → bloc logique = 6000 / 1024 = 5.
- Donc on veut le **5e bloc** du fichier.
 **Déterminer le niveau d’indirection** :
    
    - Si bloc logique < 10 → c’est un **pointeur direct**.
        
    - Sinon → peut être single, double ou triple indirect.
        
**Tant qu’il reste des niveaux d’indirection** :
    
    - Calculer l’index dans le bon bloc (inode ou bloc indirect).
        
    - Trouver l’adresse du bloc disque correspondant.
        
    - Lire ce bloc indirect si besoin (si c’est un single/double/triple indirect).
        
    - Mettre à jour le numéro de bloc logique restant.
        
    - Libérer les buffers temporaires déjà utilisés.
        
**Quand il n’y a plus de niveaux d’indirection** :
    
    - Retourner le numéro de bloc disque final.
-





✅ En résumé :

- `bmap` = traducteur entre la **position logique dans un fichier** et l’**adresse physique sur disque**.
    
- C’est lui qui utilise les pointeurs directs/indirects de l’inode.
## Exemple concret
Imaginons :

- Taille bloc = 1 Ko
    
- offset = 12 Ko
    
- Dans l’inode :
    
    - Direct[0]..Direct[9] = blocs logiques 0–9,
        
    - Single indirect = blocs logiques 10–1033.
        

➡️ offset 12 Ko = bloc logique 12  
➡️ Comme 12 > 9 → il faut aller chercher dans le **single indirect**.  
➡️ On lit le bloc de pointeurs indirects (ex. bloc #2000).  
➡️ À l’index `(12-10)=2`, on trouve le bloc disque #4500.  
➡️ Résultat : `bmap(inode, 12 Ko)` = bloc disque #4500.

- Tu demandes : “Donne-moi la page 6000 du livre”.
    
- Le système regarde : “Ah, ça correspond au **5e chapitre** (bloc logique #5)”.
    
- Si c’est dans les 10 premiers chapitres, il a l’adresse directe.
    
- Sinon, il doit ouvrir un **classeur intermédiaire** (indirect) pour trouver la bonne étagère.

voici l'algoritme écrit tel quel 


Algorithme bmap
Input:
    inode : l'inode du fichier
    offset : décalage en bytes dans le fichier
Output:
    numéro de bloc dans le file system correspondant à l'offset

Début
    1. Calculer le numéro de bloc logique dans le fichier :
       - bloc_logique = offset / taille_du_bloc

    2. Déterminer le niveau d'indirection initial à partir de l'inode :
       - Si bloc_logique est couvert par les pointeurs directs dans l'inode :
           - niveau_indirection = 0 (pointeur direct)
       - Sinon, déterminer le niveau d'indirection nécessaire (simple, double, ou triple)
    
    3. Tant qu'il reste des niveaux d'indirection :
        a. Calculer l'index correspondant dans l'inode ou le bloc indirect :
           - index = calcul de l'index dans le pointeur selon le niveau d'indirection actuel

        b. Trouver le numéro de bloc physique correspondant :
           - bloc_disque = pointeur[index]

        d. Si le niveau d'indirection actuel est le dernier :
           - Retourner bloc_disque comme résultat

        e. Lire le bloc indirect suivant :
           - Lire le contenu du bloc_disque pour accéder aux pointeurs suivants

        f. Mettre à jour le numéro de bloc logique pour le niveau suivant :
           - bloc_logique = ajuster le bloc_logique en fonction du niveau d'indirection

    4. Retourner le numéro de bloc correspondant à l'offset dans le fichier.

Fin


--- 

### Next question : Algoritme open 

![[Pasted image 20250822170522.png]]

il sert à quoi ce truuuuceuu ? 
cet algoritme open, comme son nom l'indique sert tout simplement à ouvrir un fichier, avec son mode d'ouverture et des permisssions optionelles 

donc comment ça fonctionne ? 
première chose à faire, comme le nom d'un fichier n'est pas très représentatif du fichier , on va le convertir en un inode, on va chercher son inode correspondant 
ce numéro on va le trouver grâce au répertoire dans le quel le fichier se trouve parce que c'est lui qui fait l'association Nom de fichier - N° inode du fichier 
on vérifie si le fichier existe et ou si on a les bonnes permission = sinon c'est erreur dans ta gueule
Quand c'est fait, on charge l'inode dans la incore inode table pour le garder en mémoire, 
de la on crée une entrée dans la file table pour se fichier et on fait pointer cette entrée vers le bon inode dans la I.I.T
on initialise cette entrée avec un Offset de 0, et le mode d'ouverture qu'on aura choisi 
une fois ça fait, on crée une entrée de la UFDT du processus qui a lancé cet appel système et on fait pointer le Fd du fichier vers l'entrée correspondante dans la File Table 

Si on ouvert en mode **troncature**, on vide le fichier et on libère tout les blocs disques 

faut savoir que pendant toute cette opération, l'inode est bloqué pour éviter des problèmes avec des accès concurrents 
et c'est seulement après avoir créer les entrées dans les Trois tables qu'on vient délocker l'inode pour permettre les opérations dessus

la valeur de retour est le File descriptor, c'est un entier avec qui va représenter le fichier ouvert au sein du processus et permettre d'accéder aux informations de celui ci, il est stocké dans la UFDT

#### Résumé 

L'algorithme `open` en Unix est crucial pour préparer un fichier à être utilisé par un processus. Il commence par localiser le fichier et vérifier les permissions, puis il enregistre les informations nécessaires dans les structures internes du noyau (la table des fichiers et la UFDT). Le processus reçoit un descripteur de fichier qu'il utilisera pour interagir avec le fichier. Si demandé, le fichier peut être tronqué avant d'être ouvert. Cet algorithme montre comment un système d'exploitation gère l'accès aux fichiers de manière sécurisée et structurée.


--- 

### Next Question : rappel de ce schéma mais un peu différent quand même 

![[Pasted image 20250822181947.png]]

on retrouve les trois tables qu'on a déjà vues, mais au cette fois ci une petite nuance, on a des compteurs dans les tables 

mais avant ça petit rappel 

User file desciptor table : 
table côté user mais utilisée pas le noyau, ces tables sont en RAM et donc ne font pas partie du file system
on a une table comme ça pour chaque processus actif dans l'OS 
chaque entrée de cette table est appelé un File descriptor qui sont des entiers qui pointent vers des fichiers ouverts dans la file table et qui permettent aux processus de faire des opérations sur ces fichiers, pour y accéder 
exception faite pour les fd 0,1,2 qui sont respectivement stdin, stdout et stderr

donc sur ce schéma, on voit deux UFDT, càd qu'il y a deux processus actifs 

File table : 
chaque entrée correspond a un fichier actuellement ouvert par un processus, ainsi que son offset en bytes, et de son mode d'ouverture, 
NORMALEMENT, deux fd de deux UFDT différentes ne peuvent pas pointer vers une entrée unique dans la file table même s'ils pointent vers le même fichier à l'exception d'un processus enfant et parent qui sont par nature des copies conformes l'un de l'autre 


Incore inode table  :
tous les inodes des fichiers ouverts sont chargés ici en RAM pour un accès plus rapide, ici on voit bien que si un fichier est ouvert plusieurs fois dans la file table par des processus différents, ils  pointent quand même tous vers le même inode

l'unique façon d'ouvrir un fichier et donc qu'il apparaisse ici, c'est qu'un proccessus fasse l'appel système open et il me semble que l'ordre est le suivant, charger l'inode, puis allouer une entrée dans la file table et seuleemetn après allouer une entrée dans UFDT, puis de delocker l'inode puis le processus peut accéder au fichier via son fd 

---

#### Next Question : est ce que quand un processus fais un appel système open, et que le mode d'ouverture du fichier est le mode read, est ce que le processus fait aussi un appel à l'appel sytème read ?

aha, pas con n'est ce que pas, je sais je sais je suis malinou 

la réponse est non, it doesnt, 
Ce sont deux opérations distinctes dans le système d'exploitation.

On rentre un peu plus dans les détails : 
**Appel système `open`** :

- **Fonction** : L'appel système `open` est utilisé pour ouvrir un fichier. Il prépare le fichier à être lu ou écrit (ou les deux) selon le mode d'ouverture spécifié (par exemple, lecture seule, écriture seule, ou lecture-écriture).
- rappel ce que fait open
	- convertit le nom en inode 
	- vérifie l'existence et les permissions sinon erreur
	- charge l'inode en le bloquant dans IIT 
	- alloue une entrée dans FT et l'initie avec offset à 0 et MO 
	- alloue une entrée pour ce fichier et pour le processus qui le demande dans UFDT 
	- verifie si MO est Trunc au quel cas il libère les blocs disques 
	- il délocke l'inode 
	- puis retourne le numéro du File descriptor 
* **ce que `open` ne fait pas** : Il n'accède pas directement aux données du fichier. Il ne lit ni n'écrit les données. Il ne fait que préparer le fichier pour une future utilisation.
* 
**Appel système `read`** :

- **Fonction** : L'appel système `read` est utilisé pour lire les données du fichier déjà ouvert. Le processus doit avoir un descripteur de fichier valide obtenu via `open`.
- ce que fait read : 
	- on voit ça juste après mon loulou 

le read ne fonctionnera que et uniquement si le fichier a préalablement été ouvert par un open, je préshot mais je pense que dans le read il faut de toute façon fournir le fd en paramètre de fonction 

ccl 
open et read sont indépendants : open prépare le terrain pour les autres appels systèmes 
Généralement, un programme ouvrira un fichier avec `open`, puis lira les données avec `read`

---

### Next question : Appel système read 
![[Pasted image 20250822185326.png]]
parlons en justement de ce read comment qça marche 

alors déjà on a trois paramètres en entrée : 
- le fd du fichier qu'on veut lire, YEEEES je l'avait dit jsuis trop fort 
- le nombre de bytes à lire 
- addresse d'un buffer dans l'espace user, ou on va copier les données qui vont être lues 

en sortie on va récuperer le nombre de bytes lus, si ce nombre est inférieur au chiffre qui a été entré, ça veut dire qu'on a atteint la fin du fichier 


Etapes de l'algoritme 
**Préparation**
1. Utiliser le FD pour trouver l'entrée dans la file table (offset MO, etc, ...)
2. vérifier l'accessibilité du fichier : vérifier si le fichier a bien été ouvert avec le bon mode d'ouverture 
3. on copie les paramètre dans la zone système appelée u-area (on voit juste après ce que c'est) (adresse buffer et nbre de bytes à lire)
4. on suit le curseur jusqu'à la table des inodes
5. on vérouille l'inode pour éviter que quelqu'un viennent supprimer ou modifier les données qu'on essaye de lire) 
6. on initialise un curseur dans la u-area à partir de l'offset qu'on trouve dans la file table

**Boucle de lecture**
1. on utilise bmap pour trouver le bloc disque physique grâce à l'offset 
2. dans le bloc en question, on calcule le déplacement et le nombre de bytes qu'on doit y lire 
3. si le nombre est a 0 on sort de la boucle
4. Lire le bloc
5. copier les données dans le buffer qu'on a donné en paramètre 
6. mettre à jour la u-area avec le nouvel offset, le nombre de bytes restant, 
7. libérer le buffer du bloc lu 
8. on continue tant que y a des bytes à lire 

**Nettoyage 
9. on a fini de lire donc on peut libérer l'inode et laisser d'autres processus faire leurs bails 
10. le fichier est encore ouvert donc on met à jour l'offset dans la File Table 
11. return le nombre de bytes lus

---
### Next question : c'est quoi la u-area ? 
c'est aussi une zone mémoire du noyau, qui est spécifique à chaque processus et qui contient des informations sur celui ci 
elle est aussi appelée la user area, malgré son nom, ce n’est **pas dans l’espace utilisateur**, mais bien une structure **réservée au noyau** pour stocker les infos propres à un processus.

c'est une zone plus large que les UFDT car en réalite, la u area contient la UFDT des processus **MAIS PAS QUE**, elle contient aussi 
* des informations sur l'appel système en cours comme on vient de le voir 
* les codes de retours ou erreurs des appels système 
* la UFDT du processus 
- Les **informations de scheduling** (priorité, temps CPU utilisé, etc.).
- Les **pointeurs de pile noyau** pour ce processus.
- D’autres infos de gestion du contexte.
Bref, c’est comme le **“cartable privé”** du noyau pour chaque processus.

## 📚 Métaphore

Imagine chaque élève (processus) dans une classe.

- L’élève a ses affaires (mémoire utilisateur, visible par lui).
- Le prof (noyau) garde un **dossier administratif par élève** (u-area), qui contient ses droits, ses notes, les exercices qu’il fait actuellement.
- Quand l’élève demande : “je veux lire 2000 octets dans tel fichier”, le prof copie ça dans son dossier u-area → pour suivre ce que l’élève fait.

---

### Next question : c'est quoi un pipe ? 

c'est assez simple de comprendre ce que c'est un PIPE, c'est un peu comme un fichier, mais il n'existe pas sur le disque, uniquement en mémoire
Et il ne sert qu'à transférer des données entre deux processus 
👉 C’est comme un **tuyau** (d’où le nom "pipe") :
- un processus écrit dedans (`write`)
- un autre processus lit ce qui en sort (`read`)
## Caractéristiques

- **Unidirectionnel** : les données vont dans un seul sens (processus A → processus B).
- **FIFO (First In, First Out)** : le premier octet écrit est le premier octet lu.
- **Temporaire** : les données ne restent pas, elles circulent comme dans un tuyau.
- **Basé sur file descriptors** : un pipe crée deux descripteurs :
    - un pour lire
    - un pour écrire
## Métaphore

Imagine deux pièces reliées par un **tuyau** :

- Dans la première pièce, une personne met des balles de ping-pong dans le tuyau (écriture).
    
- Dans la seconde pièce, une autre personne récupère les balles à la sortie (lecture).  
    👉 Les balles ne restent pas dans le tuyau : soit elles circulent, soit elles attendent un peu si l’autre n’a pas encore lu.

exemple simple de pipe en shell 

ls | grep ".txt"

ls écrit la liste des fichiers dans le pipe
et 
grep lit cette liste depuis l'autre bout du pipe et filtre .txt

bon là on a pas les notions des fd pcq c'est en shell 
on va faire un exemple en C pour mieux comprendre cette notion de file descriptor 

int fd[2];
pipe(fd);

j'ai mon pipe et mes deux fd

- `fd[0]` → bout **lecture**
    
- `fd[1]` → bout **écriture**

ce que je peux faire ensuite c'est 

`write(fd[1], "hello", 5);` envoie dans le pipe
`read(fd[0], buffer, 5);` lit `"hello"` de l’autre côté

là on voit un peu mieux pourquoi est ce que j'ai dit que c'est considéré un peu comme un fichier,les appels systèmes le traitent comme si s'en était un 

alors je te vois venir mon petit loup avec ta question là, vu qu'on a des fd pour un pipe, ça veut dire que ces file descriptors doivent bien référencer des entrées dans la file table qui eux même sont censés référencer un inode dans la incore inode table 

eh ben la réponse est OUI 

on a bien une entrée pour ce pipe dans la incore inode table,
mais quel inode? 
un inode de la inode liste lui est attribué comme un fichier normal ? 
la réponse est non, c'est un objet spécial qui lui est attribué dans cette table, appelé le pipe inode ou le anonymous inode 
il diffère d'un inode normal car : 
* ne correspond à **aucun fichier sur disque** (donc pas de chemin, pas de nom).
* existe uniquement en **mémoire noyau**.
* contient :
	- un **tampon circulaire** pour stocker temporairement les données (FIFO).
	- deux compteurs (lecteurs, écrivains).
	- infos de synchronisation (bloquer un lecteur si pas de données, etc.).
cet inode meurt dès que le pipe disparaît 

ensuite on a non pas une mais DEUX entrées dans la file table pour ce pipe, 
POURQUOOOOOOI ? 

rappelle toi, on peut écrire et lire dans ce fichier pipe 
donc ça veut dire deux mode d'ouverture et offset différents, deux file descriptors differents 
et donc deux entrées distinctes dans la file table, ces deux entrées pointent vers le même pipe inode dans la IIT 

on l'a vu avec le ptit script C que on peut manipuler un pipe au sein d'un même processus mais avec ce qu'on vient de voir rien ne m'empêche de le partager au sein de plusieurs processus 

allons y gaiement avec un petit exemple 

#include <stdio.h>
#include <unistd.h>
#include <string.h>

int main() {
    int fd[2];                // fd[0] = lecture, fd[1] = écriture
    pid_t pid;
    char buffer[100];

    // Création du pipe
    if (pipe(fd) == -1) {
        perror("pipe");
        return 1;
    }

    pid = fork();

    if (pid < 0) {
        perror("fork");
        return 1;
    }

    if (pid == 0) {
        // 👶 Processus fils : lit dans le pipe
        close(fd[1]); // Ferme l’extrémité écriture (inutile pour lui)

        read(fd[0], buffer, sizeof(buffer));
        printf("Fils a reçu : %s\n", buffer);

        close(fd[0]);
    } else {
        // 👨 Processus père : écrit dans le pipe
        close(fd[0]); // Ferme l’extrémité lecture (inutile pour lui)

        char message[] = "Salut mon fils 👋";
        write(fd[1], message, strlen(message) + 1);

        close(fd[1]);
    }

    return 0;
}

- On crée un **pipe** → ça donne `fd[0]` (lecture) et `fd[1]` (écriture).
    
- On fait un **fork()** → le père et le fils héritent de ces deux descripteurs.
    
- Le **fils** ferme l’écriture (`fd[1]`) et lit dans `fd[0]`.
    
- Le **père** ferme la lecture (`fd[0]`) et écrit dans `fd[1]`.
    
- Résultat : le fils reçoit `"Salut mon fils 👋"`.

---

### Next Question : algoritme pipe 

maintenant qu'on a vu ce que c'était un pipe, on va pouvoir voir l'algoritme pipe 

SCHEMA 

![[Pasted image 20250822213226.png]]

franchement pas besoin d'expliquer plus, j'ai déjà tout dit au dessus, la on a juste l'ordre dans le quel c'est fait 

allez hop on passe à la suite 

--- 

### Next Question : Question annexe 
### est ce que un processus zombie, en plus d'avoir une entrée dans la table des processus , est ce qu'il garde une u-area et par extension une UFDT ?

la réponse est non
pourquoi donc 
quand un processus a fini il appelle exit()
et en réponse le noyau : 
* ferme tous ses **fd** → les entrées dans l’UFDT sautent, et les compteurs de références dans la File Table sont décrémentés.
- libère sa **mémoire utilisateur**.
- libère sa **u-area** (donc plus d’UFDT, plus de pile noyau perso).
MAIS… le noyau garde **une petite entrée** dans la **process table** (ou `task_struct` sous Linux) :
- PID
- statut de sortie (exit code)
- infos minimales pour que le père puisse faire `wait()`
Tant que le père n’a pas fait `wait()`, le processus reste marqué comme **zombie**.
- C’est une “coquille vide” : plus de ressources, juste une ligne dans la table.
---
### Next Question : Explication de dup() 
![[Pasted image 20250822225353.png]]

c'est easyyy à comprendre 
dup sert tout simplement pour un processus donné à dupliquer un file descriptor 
ducoup ça veut dire que deux file descriptor pointent vers la même entrée dans la FILE table
donc ça veut aussi dire que toutes les modifications que tu fais via un fd, seront aussi appliqué à l'autre fd (c'est pas  la phrase la plus correcte mais je me suis compris)
exemple 
je dup(4)
je reçois le nouveau fd = 5
le fichier en mode lecture à l'offset 0 
je lis 5 bytes avec le fd 4 
je suis donc à l'offset 5 mtn 
je relis 7 bytes avec le fd 5 mais je commence aussi à l'offset 5

exemple en C 

#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>

int main() {
    int fd1 = open("test.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd1 < 0) {
        perror("open");
        return 1;
    }

    int fd2 = dup(fd1);   // crée un duplicata de fd1

    write(fd1, "Hello ", 6);  // écrit via fd1
    write(fd2, "World!\n", 7); // écrit via fd2

    close(fd1);
    close(fd2);

    return 0;
}

Le nouveau descripteur de fichier est assigné à la première entrée libre de la **User File Descriptor Table** (UFDT) du processus.- 
**Retour** : `dup` renvoie le nouveau descripteur de fichier.

--- 

### Next question : Expliquer l'appel système Write 


pas de schéma pour celui ci je suis désolé mon loulou mais on va s'en sortir sans n'est ce pas 
c'est pratiquement comme le read enfaite 
write(fd,  buf, count);

1. **`fd` (file descriptor)** :
    
    - C'est un entier qui représente le descripteur de fichier où les données seront écrites. Ce descripteur de fichier est obtenu préalablement par un appel à `open()`, `pipe()`, ou par d'autres moyens.
        
    - Par exemple, les descripteurs 0, 1, et 2 sont souvent utilisés pour l'entrée standard (`stdin`), la sortie standard (`stdout`), et l'erreur standard (`stderr`), respectivement.
        
2. **`buf` (buffer)** :
    
    - C'est un pointeur vers un tableau en mémoire (buffer) contenant les données à écrire. `write` lit ces données à partir de ce buffer et les envoie vers le fichier ou le flux associé au descripteur de fichier.
        
    - Le contenu de ce buffer n'est pas modifié par `write`.
        
3. **`count`** :
    
    - Il s'agit du nombre d'octets à écrire à partir du buffer `buf`. `write` tentera d'écrire exactement ce nombre d'octets dans le fichier ou le flux.
        

### Retour :

- **`ssize_t`** :
    
    - La fonction retourne le nombre d'octets qui ont été effectivement écrits. Ce nombre peut être inférieur à `count` si, par exemple, il y a eu une interruption, une limite atteinte, ou si le périphérique ne peut accepter que moins d'octets à ce moment-là.
        
    - Si une erreur survient, `write` retourne `-1`, et le code d'erreur peut être récupéré à l'aide de `errno`.
ce qui se passe dans le noyau : 

première étape : 
* **UFDT lookup** : le noyau regarde dans la table des descripteurs du processus (UFDT) pour trouver l’entrée correspondante à `fd`.
    
- **File Table** : cette entrée pointe vers la **File Table entry**, qui contient :
    - offset actuel (position de lecture/écriture dans le fichier)
    - flags (mode lecture/écriture)
    - pointeur vers l’inode
- **In-core inode** : le noyau trouve l’inode, puis les blocs disque (ou tampon mémoire si pipe/socket).
- - **Copie mémoire → kernel → périphérique** :
    
    - Les données du `buf` utilisateur sont copiées dans la mémoire noyau.
        
    - Ensuite envoyées au périphérique désigné par le descripteur de fichier.
    - Cette opération peut impliquer l'écriture des données sur un disque, l'envoi des données sur un réseau, ou simplement leur affichage à l'écran/terminal 
    
- **Mise à jour de l’offset** : si c’est un fichier normal, l’offset est avancé de `count` octets.

**⇒ Inode bloqué pendant tout le write et modifiable via une allocation de nouveaux blocs par le noyau. Lorsque write terminé, le noyau met à jour la taille du fichier dans le inode (si modifié).**

--- 

### Next Question : Expliquer les 2 cas de l'erreur 'no more inode'

aie aie aie, erreur critique et bloquante ici
comme tout sur cette planète, l'inode n'est pas une ressource infinie 

voici les deux cas de cette erreur 
#### Première option
on a tous simplement plus d'inodes disponibles, 
on l'a vu tout à l'heure, dans le file system, on a une inode list immuable, on a un nombre fixe d'inodes disponible ce qui veut dire que quand on crée trop de petits fichiers, on va épuiser le stock disponible d'inodes avant d'epuiser l'espace disque 
cette erreur se présente au niveau du super block, car c'est lui qui regroupe des informations sur le file system, et notamment la liste des inodes libres 
##### exemple de comment ça pourrait arriver 


- Un serveur de messagerie stockant chaque e-mail dans un fichier distinct peut finir par créer des millions de petits fichiers, consommant ainsi tous les inodes disponibles.

une solution à ça pourrait être de récréer le système de fichier avec plus d'inodes si on sait qu'on va avoir que des petits fichiers, les inodes vont prendre plus de place oui mais c'est pas grave pcqu'on a que des ptits fichiers 

- Le noyau parcourt le disque pour regarnir la liste d’inodes libres dans le superbloc.
    
- Quand on libère un fichier (unlink) :
	- Son inode est marqué comme **libre**.
    
	- Le noyau replace cet inode dans la **liste du superbloc** (si elle n’est pas pleine).
    
	- S’il n’y a plus de place dans la liste → l’inode est quand même libre, mais il ne sera pas immédiatement visible dans la liste. Il sera “re-découvert” plus tard, quand le noyau fera un balayage.
#### Deuxième option

l'erreur provient de la incore inode table en mémoire noyau , en effet, on a pas non plus des entrées illimitées dans cette table, ce qui fait que quand trop de fichiers sont ouverts, la table est saturée et ne peut plus allouer d'entrée pour de nouveaux fichiers qu'on essaye d'ouvrir ce qui conduit à cette erreur 

Solution 
- Attendre que des fichiers soient fermés.
- Le noyau libère alors des entrées de la In-core Inode Table.
##### exemple de comment ça pourrait arriver 

- Un serveur gérant des milliers de connexions client simultanées, où chaque connexion implique l'ouverture d'un fichier de log distinct, pourrait facilement remplir la Incore Inode Table si elle n'est pas dimensionnée pour gérer un tel volume.


---

### Next Question : Expliquer ou et comment détecter une erreur du mode ouverture 


Alors on en déjà un peu parlé mais on a quelque part dans la mémoire RAM du noyau, un zone qui reprend des informations sur les processus et les appels systèmes qu'il fait

#### OU ? 
 
OUI OUI c'est ça la u-area 
on a un champ spécifique qui récolte les valeurs de retours des appels système 
donc si le `open()`  se passe bien, on récupère ici l'entier du File Descriptor 
MAIS un principe accepté dans quasiment l'entièreté de l'informatique, une fonction qui renvoie -1 est une fonction qui n'a pas réussi à faire son boulot
donc si dans ce champ là on récupère -1, on peut supputer qu'il y a eu une erreur avec l'appel système 
une variable `errno` est aussi mise à jour avec plus de détails sur l'erreur en question
#### QUAND ? 

on va le voir en détail plus tard mais, ce champ est disponible à l'utlisateur à la fin de l'éxécution de l'appel sytème par le noyau 
on dit qu'un context switch (mot important) se fait et on passe du **contexte kernel** au **contexte utilisateur**  

c'est le processus qui revient en mode utilisateur, et ce qu'à ce moment là que les valeurs de retours sont visible par le programme/processus utilisateur 

alors en pratique, d'un point de vue humain, le quand c'est tout de suite, on est sur un ordre de grandeur très petit, quelque microsecondes, hop tu lances ton script, tu vois l'erreur, mais sous le manteau, c'est ce qu'il se passe 

#### Comment / Pourquoi ? 

quest ce qui peut causer une erreur ? 
voici plusieures raisons : 
- le fichier n'existe pas = **`ENOENT`**
- le fichier existe mais l'utilsateur n'a pas les permissions nécessaires pour l'ouvrir dans le mode spécifié = **`EACCES
- pareil mais avec un répertoire, t'essaye de l'ouvrir mais t'as pas les permissions pour le faire = **EISDIR**
- un problème avec le mode d'ouverture, t'as spécifié un qui n'existe pas ou bien t'en a mis des qui se contredisent =**EINVAL**
- **`ENOTDIR`** : Une partie du chemin d'accès spécifié dans `open()` n'est pas un répertoire. Cela peut se produire si vous essayez d'ouvrir un fichier à un chemin mal formé.


la plus courrante c'est l'erreurs de permisssions 


--- 

### Next question: Citer les différences en le PIPE et FIFO 

allez dans mes souvenirs cette question est un peu [[casse couille]]

on a vu ce que c'était un pipe mais on a pas vu ce que c'était un FIFO 

alors FIFO est aussi appelé **Named PIPE**
en contradiciton avec son collègue 
PIPE qui est aussi appelé **UnNamed PIPE**

alors le concept est le même c'est un tuyau de communication 
mais contrairement à PIPE qui ne vit en mémoire vive que pendant son utilisation, quand on `close()` ses deux file descriptors, lecture et écriture, il cesse d'exister et disparaît aussi vite qu'il est apparu 

ALORS QUE 
FIFO est un fichier spécial persistant qui garde une trace de lui même dans le file system 
on dit qu'il a un point de rendez vous dans le File System 

c'est de cette différence que vont venir tout les différents cas d'utilisation 

on le crée avec `mkfifo`

voici donc les principales différence


#### Création : 
- **Pipe** : on l'appelle avec la fonction `pipe()` et on récupère deux Fd pour pouvoir y accèder 
- **Fifo** : comme c'est un fichier classique, on l'appelle avec un `open()`

#### Accès  :
c'est le plus important ici 
- **Pipe** : n'est accessible que par un processus et ses héritiers, le pipe est principalement utilisé pour la communication entre un processus parent et ses processus enfants. deux processus indépendants ne peuvent pas communiquer via un Pipe 
- **FIFO** : fichier classique donc accèssible par tout le monde, par n'importe quel processus,cela permet la communication inter processus 

#### Ecrivain / lecteur :
- **Pipe** : Le tableau de descripteurs de fichiers contient deux entrées : l'une pour la lecture (`pipefd[0]`) et l'autre pour l'écriture (`pipefd[1]`). Le processus parent et les processus enfants peuvent utiliser ces descripteurs pour envoyer et recevoir des données.
- Un FIFO a un nom dans le système de fichiers, ce qui signifie qu'il existe une entrée dans un répertoire pour ce FIFO. Ce nom permet à différents processus de le localiser et de l'utiliser pour la communication avec des `open()`

#### Persistant :
- **Pipe** : vit en mémoire vive / RAM du noyau, dès que tout les processus qui utilisent ce PIPE sont morts, le noyau reprend l'inode qu'il lui a attribué 
- **FIFO**: Contrairement à un PIPE classique, un FIFO persiste dans le système de fichiers jusqu'à ce qu'il soit explicitement supprimé (via `rm` par exemple). Même après que tous les processus qui l'utilisent ont terminé, le FIFO reste accessible.

#### Limites du FIFO 
- **Problème : Risque d’erreur de nom lié au pathname** :
    
    - Comme un FIFO utilise un nom de fichier, il peut y avoir des conflits de noms ou des erreurs si le nom du FIFO n'est pas correctement géré ou s'il entre en conflit avec d'autres fichiers existants.
        
- **Problème : Temps de traitement supplémentaire à la création** :
    
    - La création d'un FIFO nécessite une interaction avec le système de fichiers, ce qui peut entraîner un temps de traitement légèrement plus long par rapport à un PIPE anonyme qui est créé en mémoire.

#### Communs aux deux 
**Données temporaires** :

- Les données écrites dans un PIPE ou un FIFO sont temporaires et sont conservées en mémoire tant qu'elles n'ont pas été lues. Une fois lues, les données ne sont plus disponibles

**Données lues dans l’ordre de la plus récente** :
    
 Les données sont lues dans l'ordre où elles ont été écrites, respectant ainsi le principe FIFO (First In, First Out).
 
**Données lues ne peuvent pas être relues** :

- Une fois les données lues à partir du PIPE ou du FIFO, elles ne peuvent plus être lues à nouveau. C'est un flux unidirectionnel où les données sont consommées au fur et à mesure.


--- 

### Next question : Expliquer la différence entre la u-area et la table des processus 

ouga ouga c'est comme comparer des pommes et des poires, ça n'a rieeen à voiir [[https://www.youtube.com/shorts/USR-bspcyK0]]

le seul élément commun qu'ils ont c'est qu'ils rassemblent tous les deux des informations sur les processus, les deux sont des structures de données maintenues par le noyau

la principale différence c'est la nature des informations qui sont collectées, 

**Table des processus**
cette table contient des informations sur chaque processus en cours d'éxecution ou en attente d'éxecution dans le système d'exploitation. 
C'est une table commune à tous les processus et chaque entrée regroupe les informations suivantes : 
- le **PID** du processus, identifiant unique de processus 
- état du processus : en cours, zombie, en attente, etc 
- priorité du processus 
- programme qui execute le proccesus 
- references au fichiers ouverts par le processus
- **Informations de planification** : Utilisées pour gérer le temps d'exécution alloué au processus.
- autres informations globales



#### Usage :

- La table des processus est utilisée par le noyau pour gérer l'ensemble des processus actifs, y compris la planification, **le changement de contexte**, et la gestion des ressources système.
    
- Elle est centrale dans la gestion multitâche du système d'exploitation, permettant au planificateur de décider quel processus doit être exécuté à tout moment

### U-Area (User Area)

#### Qu'est-ce que c'est ?

La **U-Area** (User Area) est une structure de données spécifique à chaque processus, également gérée par le noyau, mais distincte de la table des processus. Elle contient des informations privées et spécifiques au processus, souvent nécessaires pour son exécution et son interaction avec le système.

#### Contenu et Rôle :

- **Valeurs de retour des appels système** : Les résultats des appels système effectués par le processus sont stockés ici, ainsi que les erreurs éventuelles (`errno`).
    
- **Pointeurs vers la table des processus** : Un lien vers l'entrée correspondante dans la table des processus pour accéder aux informations globales.
    
- **Informations sur les descripteurs de fichiers** : Détails sur les fichiers ouverts par le processus, y compris les positions courantes dans ces fichiers.
    
- **Stack utilisateur** : Utilisée pour les appels système et le traitement des interruptions.
    
- **Références aux ressources** : Informations sur l'utilisation des ressources, comme l'utilisation de la mémoire ou les accès aux périphériques.
    
- **Données spécifiques à l'utilisateur** : Variables d'environnement, arguments de ligne de commande, et autres données propres au processus.
    

#### Usage :

- La U-Area est utilisée principalement pendant les appels système et les interruptions pour stocker les informations spécifiques au processus qui ne sont pas globales mais nécessaires pour l'exécution du processus.
    
- Elle facilite le changement de contexte en conservant des informations privées du processus qui doivent être restaurées lorsque le processus est de nouveau exécuté.
### Différences Clés

1. **Portée** :
    
    - **Table des processus** : Globale, contient des informations sur tous les processus du système.
        
    - **U-Area** : Spécifique à chaque processus, contient des informations privées et spécifiques au processus.
        
2. **Contenu** :
    
    - **Table des processus** : Contient des informations essentielles pour la gestion et la planification des processus au niveau système.
        
    - **U-Area** : Contient des informations spécifiques à l'exécution du processus, telles que les résultats des appels système, les descripteurs de fichiers, et les variables d'environnement.
        
3. **Utilisation** :
    
    - **Table des processus** : Utilisée par le noyau pour gérer la planification, l'ordonnancement, et la gestion globale des processus.
        
    - **U-Area** : Utilisée pendant l'exécution du processus pour gérer les détails spécifiques et privés du processus, notamment lors des appels système.


--- 

### Next question : Expliquer le contexte switch

c'est un méchanisme essentiel dans les systèmes d'exploitations multitâches, 
en gros les OS multitâches ne sont pas réellement multi tâches, il ont juste hérité d'une nouvelle capacité, c'est celle de pouvoir changer de processus suffisamment rapidement que pour qu'on ai l'impression qu'il travaille sur plusieurs choses en même temps 

donc en réalité il ne travaille que sur une seule tâche en même temps 
ce n'est plus le cas avec les cpu qui ont plusieurs coeurs, là les coeurs travaillent réelement en parrallèlle, tous faisant  aussi chacun du contexte switch 

Alors déjà, c'est quoi le contexte ? 

Le **contexte** d’un processus = tout ce qu’il faut pour le reprendre exactement où il s’était arrêté :

cela inclut :
- **Registres du processeur** : Les registres contiennent les données courantes et les instructions en cours de traitement, telles que le compteur de programme (PC), les registres généraux, les registres d'état, etc.
    
- **Pile du processeur (stack)** : La pile contient les appels de fonctions, les paramètres, les adresses de retour, et d'autres informations temporaires pour le processus.
    
- **Segment de code et de données** : Les instructions du programme et les données associées qui sont en mémoire.
    
- **Informations sur la mémoire** : Les pointeurs vers les pages mémoire utilisées par le processus, les tables de pages, etc.
    
- **Informations sur les descripteurs de fichiers** : Les fichiers ouverts par le processus et les positions courantes dans ces fichiers.


#### Quand et pourquoi un contexte switch se produit-il ? 

Un context switch se produit pour permettre au système d'exploitation de passer d'un processus à un autre. Cela peut arriver dans plusieurs situations :

**Planification (Scheduling)** :
- Le système d'exploitation détermine qu'il est temps de passer à un autre processus en fonction d'une stratégie de planification (par exemple, le temps alloué au processus courant est écoulé, ou un processus de plus haute priorité est prêt à s'exécuter).

**Interruption matérielle** :
- Un périphérique matériel (comme une horloge, un disque dur, ou une carte réseau) envoie une interruption au processeur, ce qui peut entraîner un context switch si un processus lié à cet événement doit être exécuté.

**Appel système ou événement bloquant** :
    
- Un processus peut effectuer une opération qui le bloque (par exemple, attendre l'entrée/sortie ou dormir pendant un certain temps). Dans ce cas, un context switch permet au système de donner du temps CPU à un autre processus pendant que le processus actuel attend.
        
**Interruption logicielle (signal)** :
    
- Un signal envoyé à un processus peut déclencher un context switch si le traitement du signal nécessite de passer à un autre processus.


Comment le contexte switch se déroule-t-il ? 

1. **Sauvegarde du contexte actuel** et et de tout ce qu'il y a dedans, donc on parle des registres, de la pile noyau , le compteur du programme, dans le PCB 
2. **Selection du nouveau processus :** 
3. **Chargement du contexte du nouveau processus** : Une fois le processus sélectionné, le système d'exploitation charge le contexte de ce processus à partir de son PCB.
4. **Reprise de l'exécution** : Enfin, le processeur reprend l'exécution à l'endroit où le nouveau processus s'était arrêté, en utilisant les informations 

#### Impact du context switch

**Temps d'exécution** :

- Le context switch n'est pas gratuit : il introduit une certaine latence car le CPU doit arrêter ce qu'il fait, sauvegarder l'état actuel, charger l'état du nouveau processus, et reprendre l'exécution. Ce coût est appelé **overhead**

- **Performance** :
    
    - Un nombre excessif de context switches peut dégrader les performances globales du système, car plus de temps est passé à changer de contexte qu'à exécuter les processus eux-mêmes.
        
- **Multitâche** :
    
    - Malgré le coût, le context switch est ce qui permet le **multitâche** : l'illusion qu'un ordinateur exécute plusieurs tâches simultanément, en donnant à chaque processus un petit "bout" de temps CPU.


voici un petit exemple de contexte switch vitef concret : 

on a trois processus en cours d'éxecution : 

- **Processus A** : Un programme de traitement de texte que l'utilisateur utilise activement pour rédiger un document.
    
- **Processus B** : Un programme de sauvegarde en arrière-plan, qui copie des fichiers sur un disque externe.
    
- **Processus C** : Un programme de lecture multimédia, qui diffuse de la musique en continu

### Étape 1 : Processus A en cours d'exécution

- **Situation actuelle** : Le processus A (le traitement de texte) est en cours d'exécution. L'utilisateur tape sur son clavier, et le texte s'affiche à l'écran.
    
- **Contexte actuel** : Le CPU exécute les instructions du processus A, gérant les frappes clavier, la mise à jour du texte à l'écran, et l'enregistrement automatique du document.
-
### Étape 2 : Interruption du timer (horloge du système)

- **Planification** : Après quelques millisecondes, une interruption du timer (une horloge système qui déclenche régulièrement des interruptions) se produit. Cette interruption signale au noyau que le quantum de temps alloué au processus A est terminé.
    
- **Décision du noyau** : Le planificateur du noyau (scheduler) décide que le processus A a utilisé suffisamment de temps CPU pour le moment et qu'il est temps de donner à un autre processus une chance de s'exécuter. Le noyau déclenche alors un context switch.

### Étape 3 : Sauvegarde du contexte du processus A

- **Sauvegarde** : Le noyau sauvegarde l'état complet du processus A dans son Process Control Block (PCB), y compris le contenu des registres du CPU, la position dans le fichier texte, et d'autres informations critiques.
    
- **Nouveau processus** : Le noyau examine la file d'attente des processus prêts à s'exécuter et choisit le processus B (le programme de sauvegarde) pour s'exécuter ensuite, car il est prioritaire à ce moment-là

### Étape 4 : Chargement du contexte du processus B

- **Chargement** : Le noyau charge le contexte du processus B à partir de son PCB. Les registres du CPU sont restaurés pour refléter l'état du processus B, et le CPU est prêt à exécuter les instructions du processus B.
    
- **Reprise de l'exécution** : Le CPU commence à exécuter le processus B, qui poursuit la copie des fichiers sur le disque externe.

### Étape 5 : Un autre événement déclenche un nouveau context switch

- **Interruption d'I/O** : Pendant que le processus B est en cours d'exécution, il attend que des données soient écrites sur le disque externe. Une opération d'entrée/sortie (I/O) est souvent lente comparée à la vitesse du CPU, donc le processus B se retrouve en état de blocage, attendant que le disque termine l'écriture.
    
- **Décision du noyau** : Le noyau reconnaît que le processus B est bloqué en attente d'I/O et décide de ne pas gaspiller de temps CPU précieux. Il déclenche un nouveau context switch pour passer à un autre processus prêt à s'exécuter, comme le processus C (le lecteur multimédia).
    

### Étape 6 : Chargement du contexte du processus C

- **Sauvegarde de B** : Le noyau sauvegarde l'état du processus B (qui attend l'I/O) et charge l'état du processus C.
    
- **Reprise de l'exécution** : Le processus C commence à diffuser la musique en continu, utilisant le CPU pour décoder les fichiers audio et les envoyer au périphérique de sortie.

**Quantum de temps** :

- Le **quantum de temps** est la durée pendant laquelle un processus est autorisé à s'exécuter avant qu'un context switch ne soit forcé par le système d'exploitation. Ce quantum de temps est typiquement de l'ordre de quelques millisecondes (par exemple, 10 à 100 ms).
À l'échelle humaine, cette période est extrêmement courte, et l'ordinateur peut effectuer des centaines de context switches en une seule seconde.

on je répète one little time les quatre causes d'un switch context  : 

--- 
### Next question : Expliquer les trois parties d'un contexte Processus 

alors on l'a survollé avant mais maintenant on va rentrer dans le gras du bouzin 
tout ce qui permet au processus de fonctionner est stocké dans le contexte de celui 

ce contexte est divisé en 3 parties : 

le contexte utilsateur, le contexte registre et le contexte système 

allons un peu dans les détails : 


#### Contexte utilisateur 

c qwa ? 
ce contexte reprends les informations specifique au processus lorsqu'il s'éxécute en mode utilisateur, càd en dehors des privilèges du noyau.il contient toutes les données nécessaire pour le processus lorsqu'il éxecute du code utilisateur, comme un programme ou une application. 

voici ce qu'il contient : 
- **Espace d'addressage utilisateur** : Inclut les segments de mémoire alloués au processus, comme le segment de code (où les instructions du programme sont stockées), - et le segment de tas (heap) pour les allocations dynamiques.
- **Pile utilisateur** : utilisée pour stocker les appels de fonction, les variables locales, et les addresses de retour lorsque le processus exécute des instruction en mode utilsateur 
- **Descripteurs de fichiers** : Références aux fichiers ouverts par le processus, permettant des op!
  rations d'entrée/sortie sur ces fichiers.
- **Variables d'environnement** : Informations spécifiques au processus, telles que les variables d'environnement définies pour le programme.

#### Contexte Registre 

c qwa ? 

ce contexte fais référence au registre internes du processeur qui sont utilisés par le processus pendant son execution 
Ces registres contiennent des informations critiques pour l'exécution d'instructions, telles que les valeurs des variables temporaires, les adresses mémoire, et les informations de contrôle.

#### Contenu

- **Registres généraux** : Contiennent des données temporaires, des adresses, et des résultats intermédiaires utilisés par le processus.
- **Compteur de programme (Program Counter, PC)** : Indique l'adresse de la prochaine instruction à exécuter pour le processus.
- **Registre d'état** : Contient des drapeaux (flags) indiquant l'état du processeur, comme les résultats de comparaisons ou les permissions d'exécution.
- **Pointeur de pile (Stack Pointer, SP)** : Indique l'emplacement actuel dans la pile (stack) du processus, utilisé pour les appels de fonction et les retours.
- **Registre de base (Base Pointer, BP)** : Utilisé pour la gestion des cadres de pile (stack frames), facilitant l'accès aux variables locales et aux paramètres de fonction.
#### Contexte système

#### Description

Le **contexte système** (ou **system context**) comprend les informations que le noyau utilise pour gérer et contrôler l'exécution du processus. Ce contexte est accessible lorsque le processus est en mode noyau, c'est-à-dire lorsqu'il exécute des appels système ou interagit directement avec le matériel.

#### Contenu

- **Table des pages** : Utilisée pour la gestion de la mémoire virtuelle, associant les adresses virtuelles du processus aux adresses physiques en mémoire.
    
- **Informations sur la planification** : Priorité du processus, état (en cours d'exécution, en attente, bloqué, etc.), et autres paramètres utilisés par le planificateur du noyau.
    
- **Informations sur les signaux** : Gère les signaux envoyés au processus, comme les interruptions ou les exceptions.
    
- **Liste des descripteurs de fichiers du noyau** : Entrées dans la table des fichiers du noyau, représentant les fichiers ouverts par le processus avec les modes d'accès et les positions actuelles.
    
- **Identifiants du processus** : Inclut le PID (Process Identifier), les identifiants de groupe, et les autres informations de contrôle.

je déteste cette question parce que y a pleins de nouveaux mots que je no comprendo 

donc on va essayer de comprendre chaque contexte avec une métaphore 

image une entreprise (le système d'exploitation)
qui embauche des travailleurs (les processus)


voici comment dans cette métaphore est divisé le contexte 

le bureau dans le quel travaille l'employé est le **contexte utilisateur** c'est là ou sont stockés tous les outils et documens dont il a besoin pour accomplir ses tâches habituelles : ordinateur, dossier, ses notes et ses fournitures de bureau etc 

c'est ses outils là que le travailleur utilise pour remplir ses tâches tout comme un processus utilise son contexte utilisateur pour effectuer ses tâches également

ensuite on a le **contexte registre** qui est représenté par la mémoire immédiate du travailleur, il retient aux moments 't' ou est ce qu'il en est dans son travail, quelle tâche il est en train d'effectuer, quelle tâche vient après, quelle décision prendre etc

tout ça dans les processus sont stockées dans les registres du processeur, qui stocke ce que le processus fait en ce moment même, 

ça permet notamment lors d'un contexte switch, de reprendre exactement là ou il en était 

et le dernier c'est le contexte système, qui est le contexte le plus éloignée symboliquement du procuessus en cours puisqu'il stocke des informations utile pour le noyau 
ici dans l'entreprise, ce rôle est joué par la gestion administrative du travailleur, qui gère le travaileur, son horaire, sa priorité, ses projets en cours, et ses accès aux ressources de l'entreprises 
cette gestion administrative est donc le contexte système, le noyau(l'administration ) garde un trace des ressources allouées au processus (comme la mémoire disponible et les fichiers ouverts), permission d'accès et priorité dans la planification globale

--- 

### Next question : Expliquer le fork plus en profondeur 

on sait à quoi sert un fork mais mtn on va voir ça : 
![[Pasted image 20250823200322.png]]


déjà ajout de savoir, fork() est le seul moyen pour un utilsateur de créer un nouveau processus 

dooonc que fait l'algoritme 

#### 1ère étape : Vérification des ressources 
les ressources sont : entrée dans la table des processus, espace mémoire, file descriptor, etc 
si il n'y en a pas assez, le fork() échoue 

#### 2èrme étape : allouer une entrée dans la table des processus 
le noyau alloue une nouvelle entrée dans la table des processus pour l'enfant

#### 3ème étape : mise à l'état initial 'encours de création '

#### 4ième étape : copie du contexte du parent : 
le noyau effectue une copie du contexte utilisateur du parent pour l'enfant, ce n'est pour le moment qu'une copie logique, càd que les deux processus partagent la même mémoire, une scission se fera quand un des deux processus voudra modifier qqch 
les fd sont égalements copiés, les deux processus peuvent accéder aux mêmes ficheirs 

#### 5ième étape : incrémentation des compteurs de références 
celui de la file table ainsi que celui de la inode incore table 

#### 6ième étape : préparation du contexte système 
le noyau prépare le contexte système du gosse, il crée un contexte "dummy" pour le processus enfant 
le contexte dummy est un faux contexte sauvegardé que le noyau place dans la pile noyau du processus enfant, 
Le noyau doit lui fabriquer un **état initial artificiel** pour qu’il “reprenne” là où le parent en était, mais avec `fork()` qui renvoie 0.
## Métaphore

Imagine que tu veux cloner un joueur dans un jeu vidéo :

- Le parent joue, il appuie sur START → pause → on sauvegarde son état.
    
- On crée un clone (enfant) → mais ce clone n’a jamais appuyé sur START lui-même.
    
- Pour qu’il puisse continuer la partie, on lui donne un **sauvegarde fictive** (dummy context) qui dit :
    
    - tu commences exactement au même endroit,
        
    - sauf que ton compteur de retour dit “0, tu es l’enfant”.
        



## ✅ Résumé

- Le **contexte dummy** est un état artificiel préparé par le noyau pour un nouveau processus enfant.
    
- Il sert à ce que l’enfant, quand il sera élu, **croie qu’il vient de sortir de `fork()`**.
    
- Cela garantit que parent et enfant reprennent **au même endroit du code**, mais avec des valeurs de retour différentes.

#### 7ième étape **Mise en état "ready to run"** :

- Une fois que tout est configuré, le noyau place le processus enfant dans l'état "ready to run". Cela signifie que le processus est prêt à être exécuté par le CPU dès que le planificateur le choisit.
    
- Le `fork()` renvoie alors le PID de l'enfant au processus parent et 0 au processus enfant, indiquant ainsi qu'ils peuvent maintenant s'exécuter indépendamment.
--- 

### Next question : Expliquer l'algoritme sleep 

petit rappel, on a déjà un peu parlé du sleep des processus, dans le contexte switch,  lorsqu'un processus se met en sleep(), le noyau fait un contexte switch, et c'est ce qu'on va voir ici mon ptit poulet 

tu t'en doutes,s'il existe un sleep qui fait passer le processus de éxecuté en mode noyau à celui de endormi en mémoire. il existe aussi un wake up qui fait passer le processus du mode endormi à prêt à tourner 

un processus se met en mode sleep quand ?????? 
souvent c'est pendant l'éxecution d'un appel sytème, qui fait que le processus attend une ressource ou un évènement 

l'évènement de par sa nature d'entité abstraite, peut provoquer des 'anomalies' : 
si plusieurs processus sont en attente de cet évènement, ils sont tous révéillés d'un coup , ce qui peut foutre un peu le bordel 
plusieurs évènements distincts peuvent être représentés par la même addressse (ne me demande pas pourquoi). Ca veut dire que si l'un des évènements se produit, c'est le caca parce que ça va réveiller tout les processus qui étaient en attente sur cette addresse là, même ceux qui n'attendaient pas cet évènement là 

#### Explication de l'algoritme sleep 

Après cette agréable mise en bouche, parlons de l'algoritme en lui même, que se passe-t-il quand il est éxécuté ? 
c'est parti 

SCHEMA 
![[Pasted image 20250825110628.png]]
![[Pasted image 20250825110637.png]]
c'est le même schéma les deux, c'est pcq dans le syllabus 

que se passe tisse dans ce algoritme là 

#### Inputs (faut bien comprendre ici ):
- **addresse du sleep** : c'est l'addresse mémoire d'une file d'attente de sommeil, cette addresse est la fameuse addresse de l'évènement que doit attendre le processus, c'est comme une salle d'attente ou le processus va attendre que le docteur (évènement) l'appelle avant de pourvoir le réveiller 
- **priorité** : important aussi, cette priorité va servir à deux choses pour cet algortime : 
	- permettre au scheduler du noyau d'estimer la priorité de ce processus au réveil et donc de l'éxecuter plus ou moins rapidement en fonction
	- mais aussi et surtout pour classer ce processus endormi en deux catégories différentes : 
		- **Non interrruptible** : le processus ne peut être réveillé quand par l'évènement qui est censé le réveiller, celui qui est visé par l'addresse du sleep, ce genre de processus est plus rare et concerne des processus qui effectuent des actions critiques 
		- **Interruptible** : plus classique ici, le processus peut être interrompu par un signal qui le réveille 
#### Outputs : 
en fonction de la priorité qu'on a donné en entrée, l'output va nous donner des informations sur comment le processus s'est réveillé :
- 1 si le processus à été réveillé par un signal 
- 0 si le processus à été réveillé normalement par son évènement 
- longjmp si c'est la cata, le processus est réveillé par un signal qu'il ne gère pas 

métaphoriquement c'est comme si moi (processus) je suis dans le couloir en train d'attendre mon tour à mon examen oral (addresse de sleep) , trois cas se présentent :
- 0, l'élève avant moi a fini et c'est mon tour de passer comme prévu 
- 1, l'élève avant moi a fini mais le prof prend une pause et me dit d'aller prendre un café avec lui 
- longjmp, l'école prend subitement feu et c'est la panique, c'est pas du tout prévu 



#### 1ère étape : Augmentation du niveau d'éxecution 
dans un premier temps, le noyau va drastiquement augmenter le niveau d'éxecution du processus qui va dormir. Pourquoi me diras tu ? c'est pour mettre le proccessus en sommeil de manière sûre et pour éviter que des interruptions viens perturber le processus

#### 2ième étape : Mise du processus en état sleep 
à partir d'ici, le processus arrête de faire ce qu'il était en train de faire, il ne pourra pas continuer tant que l'évènement attendu ne se produit pas. Le processus est placé dans l'addresse de sleep qu'on a spécifié en entrée, qui pour rappel est l'addresse de l'évènement "réveillateur"
On peut y mettre plusieurs processus dans cette hash queue, de cette manière, l'évènement pourra les réveiller tous en même temps, comme dans une baraque millitaire ou le capitaine crie 'debout bande de mauviettes'

#### 3ième étape : sauvegarde de l'état
l'addresse du sleep est ensuite sauvegarde dans la table des processus, et la priorité du processus est ajustée en fonction de l'importance ou de l'urgence de l'évènement attendu. 
Par exemple si un événement est probable ou critique, la priorité du processus pourrait être modifié pour qu'il soit réveillé immédiatement dès que l'événement se produit. 

#### 4ième étape : Context switch 
Si le processus endormi ne doit pas être interrompu par des signaux (ou si aucun signal n'est en attente), le noyau effectue un context switch. Le contexte switch est nécessaire pour que le système puisse exécuter d'autres processus pendant que celui-ci est en sommeil. Le niveau d'exécution est alors rétabli à son ancien niveau, permettant ainsi à d'autres interruptions de se produire.
#### 5ième étape : Vérification des signaux 
Si un signal pertinent est reçu par le processus pendant qu'il est en sommeil, le noyau doit décider s'il doit réveiller le processus ou continuer à le laisser en sommeil. Si un signal critique est détecté, l'algorithme **longjmp** pourrait être exécuté, permettant de restaurer le contexte précédent et de réveiller le processus.

#### 6. Retour du contrôle

Finalement, le contrôle est rendu au processus ou au noyau en fonction des circonstances (par exemple, si un signal a été traité ou non). Le processus restera en sommeil jusqu'à ce qu'il soit réveillé par l'algorithme **wakeup**, qui intervient lorsque l'événement attendu se produit.


différence entre priorité et scheduling
## 1. Priorité (du processus)

- C’est une **valeur de scheduling** : elle dit au planificateur _“ce processus est plus ou moins important que les autres”_.
    
- Sert à choisir **qui sera exécuté** quand plusieurs processus sont prêts.
    
- Dans l’algorithme `sleep`, la priorité joue aussi un rôle spécial :
    
    - si > 0 → sommeil **interruptible** (par un signal).
        
    - si ≤ 0 → sommeil **non interruptible**.
        

👉 **En gros : priorité = importance du processus**.

## 2. Niveau d’exécution (du noyau)

- C’est le **niveau de protection / masque d’interruptions** du CPU pendant que le noyau travaille.
    
- Quand on dit “augmenter le niveau d’exécution” → ça veut dire **désactiver certaines interruptions** pour exécuter un code critique sans être coupé.
    
- C’est purement technique, local au noyau, pour éviter les incohérences dans les structures de données.
    

👉 **En gros : niveau d’exécution = verrouillage contre interruptions.**

---

### Next Question : Expliquer les appels systèmes 
![[Pasted image 20250827213217.png]]
alors on en a vu pleins
sleep, wakeup, bmap, write, read, open, tout ça 
mais on a pas vu en profoondeur ce qu'ils représentent 

c'est le seul moyen qu'ont les utilisateurs pour intéragir avec le noyau de l'OS et d'éxecuter des tâches privilégiées (manipuler des fichiers, gérer les processus, etc... ) 

1. Définition d'un appel système 
Un **appel système** est une fonction spéciale qui permet à un programme utilisateur de demander un service au noyau du système d'exploitation. C'est un mécanisme contrôlé et sécurisé par lequel les applications peuvent interagir avec le matériel ou effectuer des opérations sensibles, comme l'allocation de mémoire ou l'exécution de programmes.
2. Pourquoi les appels système sont nécessaires ?
tous les programmes s'éxecutent en mode utilisateur, une zone de privilège avec des droits restreints pour éviter un accès direct au matériel. Le noyau lui fonctionne en mode noyau, il a un accès complet aux ressources. L'appel système va kémander l'aide du noyau qui va effectuer des tâches en son nom 

ok bon ça c'est la version facile de chatgpt, nous on veut du détail, comment un appel système impacte les structures de données du noyau, toussa toussa 

Voici comment fonctionnent les appels systèmes niveau algoritmique lets gooo 

1. Déclenchement d'un appel système
Quand on veut l'intervention du noyau pour faire qqch on fait un appel système, cette appel système provoque ce qu'on appelle un OS TRAP, qui force le processus à passer du mode utilisateur au mode noyau 
**Trap** : C'est une sorte de signal envoyé au noyau pour indiquer qu'un programme utilisateur a besoin d'un service particulier que seul le noyau peut fournir.
Un numéro identifiant l'appel système est aussi passé au noyau

2. Identification et préparation 
- **Recherche de l'appel système** : Une fois que la trap est déclenchée, le noyau identifie l'appel système spécifique à traiter en recherchant son numéro dans sa table des appels systèmes. 
  Chaque appel sytème est identifié est identifié par un numéro unique qui permet au noyau de savoir quelle routine (fonction système) du noyau doit être exécutée. 
- **Copie des paramètres** : Le noyau détermine le nombre de paramètres que cet appel système nécessite. Ces paramètres sont copiés depuis l'espace d'addressage du programme vers la U-AREA pour que le noyau puisse travailler dessus en toute sécurité 

3. Sauvegarde du contexte
Avant de passer à l'éxecution de l'appel système en tant que tel, le noyau sauvegarde le contexte courant du processus utilisateur. Ce contexte inclut l'état actuel des registres, le compteur de programme, et d'autres informations essentielle qui permettront de reprendre l'éxecution du programme utilisateur après l'appel système

4. Execution de l'appel système 
Maintenant qu'on a tout pour executer l'appel système, on va pouvoir l'éxecuter, pour ça : 
- Le noyau va appeler la routine qui correspond à son entrée dans la table des appels systèmes 
- et le noyau va aussi faire de la gestion des erreurs, il vérifie si tout c'est bien passé pendant l'éxecution, si non le noyau met à jour un registre spécifique pour indiquer cette erreur

4. Restauration du context et retour:
- **Restauration du contexte** : Une fois l'appel système exécuté, le noyau restaure le contexte du processus utilisateur à partir de la sauvegarde précédemment effectuée.
- **Retour des résultats** : les résultats de l'appel système sont placés dans les registres appropriés 
- **Retour en mode utilisateur** : Enfin le processus repasse en mode utilisateur, reprenant son éxecution normal, c'est ici qu'il a accès aux résultats de l'appel système


Exemple rapide : 

Prenons l'exemple d'un appel système `read()` :

1. **Le programme utilisateur appelle `read(fd, buffer, size)`** pour lire des données d'un fichier.
    
2. **Trap déclenchée** : Une interruption logicielle force le CPU à passer en mode noyau.
    
3. **Le noyau identifie `read`** : Le noyau utilise le numéro de l'appel système pour identifier la routine `read`.
    
4. **Paramètres copiés** : Les paramètres `fd`, `buffer`, et `size` sont copiés dans la U-Area.
    
5. **Exécution** : La routine `read` du noyau lit les données depuis le fichier et les stocke dans le `buffer`.
    
6. **Retour et gestion d'erreur** : Le nombre d'octets lus est placé dans un registre. S'il y a eu une erreur, celle-ci est signalée via le bit de carry et le numéro de l'erreur.
    
7. **Restauration et retour** : Le contexte utilisateur est restauré et le noyau repasse en mode utilisateur.


---

### Next Question : Expliquer les interruptions 

---

### Next Question : Expliquer la gestion et les traitements des signaux

--- 

### Next Question : Expliquer les sémaphores et ces primitives 

okk ici c'est de l'OS 2 biddi boy, je pense que tout le cours tourne autour des ces sémaphore donc il est essentiel de comprendre ce que c'est 

bon en deux mots, ptite intro, les sémaphores c'est la solution au problème suivant : 
j'ai deux processus qui veulent accéder à la même ressource,  comment faire en sorte qu'ils puissent y accèder en même temps sans ce marcher l'un sur l'autre 
ici on passe dans le monde de la synchronisation des processus => les sémaphores 

une sémaphore est une variable entière spéciale qui permet de contrôler l'accès à une ressource commune. 
il est défini comme un nombre, qui indique le nombre de ressources disponibles ou bien l'état d'une ressource

je répète pour ma mémoire, une sémaphore est une variable entière (est un entier, un int, un nombre appartenant à l'ensemble des entiers )

elle (la variable) est utilisée pour : 
- **Contrôler l'accès** à une ressource partagée (fichier, section en mémoire, périphérique)
- **Synchroniser l'éxecution** de plusieurs processus 

C'est un compteur protégé qui dit combien de processus peuvent accéder à une ressource en même temps

on a deux types de sémaphores : 
- **Sémaphores binaires ou Mutex** : 
	- Deux valeurs possibles seulement : 0 ou 1 
	- Servent à garantir un accès EXCLUSIF à la ressource, y a que un processus qui la touche et qui peut la kayakoBEME à la fois 
- **Sémaphore compteur (counting semaphore)**: 
	- la valeur est obligatoirement plus ou égale à 0 
	- sert à compter combien d'instances d'une ressource est disponible

On peut voir ça comme les places d'un parking, les sémaphores étant les places restantes et le parking étant la ressource partagée : 
- un parking publique avec 30 places , càd Sémaphore compteur initialisé à 30, et décrémente dès qu'une voiture (processus) entre et invérsément dès qu'une voiture sort 
- une place publique de parking dans la rue, une seule place disponible, mutex/semaphore binaire à 1, puis tombe à 0 dès qu'une voiture se gare, aucune autre voiture ne peut se garer tant que la voiture initialement garée ne décide de partir 

Voilà c'est simple

je rerépète pour ma mémoire, deux types de sémaphores: 
mutex, sémaphore binaire : qui agit comme un verrou, un accès unique à une ressource
semaphore compteur : entier positif qui gère l'accès à plusieurs instances d'une ressource

ensuite on a les primitives, c'est les opérations qu'on peut faire sur les sémaphores, 
donc incrémenter et décrementer le sémaphore 
on en a deux, P(proberen/wait/down) qui décremente avec une petite subtilité quand même et V(verhogen/signal/up) qui incrémente
c'est des opérations atomiques donc non interrompables

métaphore du parking, 
P() correspond à prendre un ticket en entrant dans le parking 
et 
V() correspond à rendre ce même ticket en sortant du parking

petites subtilités et questions : 
- que se passe-t-il si le sémaphore est déjà à 0 quand on essaie de rentrer dans le parking (quand on fait un PROBEREN P() )? 
	- Dans ce cas la, on attend seulement qu'un autre processus fasse un VERHOGEN, on dit que le processus est bloqué en attendant, comme dans la vraie vie, il fait la file comme un gentil garçon tout sage

faire un P() quand le sémaphore est à 0 décrémente quand même le sémaphore dans les négatifs mais ne laisse pas l'accès pour autant 


JE REREPETES ENCORE PTIT INSOLENT QUE TU ES LA 

on utilise des sémaphore pour des opérations de SYNCHRONISATION telles que :
- **Exclusion mutuelle** avec mutex (d'OU LE NOM CONNARD), on s'assure ainsi qu'une ressource n'est utilsée que par un seul processus à la fois 
- **Synchronisation** : Gérer l'ordre d'exécution entre différents processus ou threads. Par exemple, un processus peut attendre qu'un autre termine une tâche avant de continuer, en utilisant un sémaphore pour synchroniser leurs exécutions. (copié collé de chatgpt)
- **Comptage des ressources** : Les sémaphores peuvent être utilisés pour gérer un pool de ressources limitées, comme un ensemble de connexions à une base de données. Le sémaphore compteur est initialisé au nombre de ressources disponibles, et chaque opération P diminue le compteur, tandis que chaque opération V l'augmente
- (pas bien compris celle là)

Propriétés des sémaphores : 
- atomique, déjà dit, ça veut dire que si l'opération commence, elle est garantie de se terminer sans qu'on la dérange, sans interruptions 
- **Pas de busy waiting** : ça veut tout simplement dire que le processus qui attend ne boucle pas quand il attend que le sémaphore s'incrémente, pas de boucle inutile dans le code quoi


Ok je vais mettre du code avec une utilisation de sémaphore pour comprendre concrètement tout ça 

#include <stdio.h>
#include <pthread.h>
#include <semaphore.h>

**// Déclaration du sémaphore**
sem_t semaphore;

// Fonction que chaque thread va exécuter
void* print_document(void* arg) {
    int process_num = *((int*)arg);

    // Demander l'accès à l'imprimante (P opération)
    sem_wait(&semaphore);

    // Section critique : accès à l'imprimante
    printf("Processus %d : Impression en cours...\n", process_num);
    sleep(2); // Simule le temps d'impression
    printf("Processus %d : Impression terminée.\n", process_num);

    // Libérer l'accès à l'imprimante (V opération)
    sem_post(&semaphore);

    return NULL;
}

int main() {
    // Initialiser le sémaphore à 1 pour une seule ressource (l'imprimante)
    sem_init(&semaphore, 0, 1);

    pthread_t processes[3];
    int process_ids[3] = {1, 2, 3};

    // Créer trois threads/processus
    for(int i = 0; i < 3; i++) {
        pthread_create(&processes[i], NULL, print_document, &process_ids[i]);
    }

    // Attendre que tous les threads se terminent
    for(int i = 0; i < 3; i++) {
        pthread_join(processes[i], NULL);
    }

    // Détruire le sémaphore
    sem_destroy(&semaphore);

    return 0;
}


OK EXPLICATIONS MTNNN 

- **Inititalisation du sémaphore** : 
Le sémaphore `semaphore` est initialisé à 1 avec `sem_init(&semaphore, 0, 1);`. Cela signifie qu'une seule instance d'accès à la ressource (l'imprimante) est permise à la fois.

- **Création des Threads** :
Trois threads sont créés, représentant trois processus distincts qui veulent accéder à l'imprimante.

- **Opération `P` (sem_wait)** :
    
    - Avant d'accéder à l'imprimante, chaque processus appelle `sem_wait(&semaphore);`. Cela diminue la valeur du sémaphore. Si la valeur du sémaphore est déjà 0 (indiquant que l'imprimante est occupée), le processus est bloqué jusqu'à ce que le sémaphore soit à nouveau disponible.
        
- **Section Critique** :
    
    - Une fois qu'un processus entre dans la section critique, il simule l'impression d'un document en affichant un message et en "dormant" pendant 2 secondes.
        
- **Opération `V` (sem_post)** :
    
    - Après avoir terminé l'impression, le processus appelle `sem_post(&semaphore);`, ce qui augmente la valeur du sémaphore. Si d'autres processus sont en attente, l'un d'entre eux sera réveillé et pourra accéder à l'imprimante.
        
- **Destruction du Sémaphore** :
    
    - Une fois que tous les processus ont terminé, le sémaphore est détruit avec `sem_destroy(&semaphore);`.


Encore une métaphore pcq on en a jamais assez, 
une bibliothèque cette fois ci, avec un livre ultra populaire en un seul exemplaire
**Le gardien ( la sémaphore)** va s'assurer qu'une seule personne à la fois peut accéder à la salle ou est stocké ce livre


#### Opération P (Wait) - Demander la clé

- Quand une personne (disons, le **Processus A**) arrive pour lire le livre, elle doit d'abord demander la clé au gardien. Si le gardien a la clé (c'est-à-dire que personne n'est en train de lire le livre), il la donne à la personne. La personne peut alors entrer dans la salle de lecture et commencer à lire le livre.
    
- Si un autre lecteur (le **Processus B**) arrive pendant que le Processus A lit déjà le livre, le gardien doit lui dire d'attendre. Le Processus B devra patienter jusqu'à ce que la clé soit rendue.
    

#### Opération V (Signal) - Rendre la clé

- Une fois que le Processus A a terminé de lire le livre, il sort de la salle de lecture et rend la clé au gardien. Le gardien peut maintenant donner la clé à la prochaine personne en attente (Processus B) pour qu'elle puisse entrer à son tour et lire le livre.


Ok c'est bon je pense que tout le monde commence à saisir l'idée là j'arrête avec les métaphores 


---

### Next Question : Expliquer les variables propres, partagées et locales 


les trois termes vont définir la portée de la variable, c'est à dire jusqu'ou elle est accessible

**Variables locales** => définies dans une fonction ou un bloc de code, la portée se limite a se bloc, elle existe le temps d'éxécution de ce bloc 
exemple 

void maFonction() {
    int locale = 5;  // Variable locale
    printf("Valeur locale: %d\n", locale);
}
printf("Valeur locale: %d\n", locale); // ça va créer une erreur ici

Métaphore : une **feuille de brouillon personnelle** que tu utilises pendant un exercice, puis que tu jettes après.


**Variables propres** => ou variables Privées, variables spécifiques à un processus. portée spécifique au processus en cours 
Elles sont utilisées lorsque chaque thread ou processus doit avoir son propre état indépendant. Cela évite les problèmes de concurrence, car chaque thread a sa propre version de la variable.
Chaque **processus** a **sa propre copie** de la variable → donc pas visibles/partagées entre processus, mais elles persistent tout au long de la vie du processus.

int compteur = 0;   // variable globale propre au processus

void f() {
    static int cache = 0; // variable statique locale à f(), persiste entre appels
}

Métaphore : un **casier personnel** que tu gardes toute l’année → il reste même quand tu changes de salle (appel de fonction).

**Variables partagées** : Les variables partagées sont accessibles par plusieurs threads ou processus. Elles existent généralement dans une zone de mémoire partagée, ce qui permet à plusieurs threads ou processus de les lire et de les modifier.
Elles n’existent pas par défaut → il faut un mécanisme explicite pour les rendre partagées :
- **Threads** → toutes les variables globales sont automatiquement partagées car ils partagent le même espace mémoire.
- **Entre processus** → il faut utiliser la **mémoire partagée** (`shm_open`, `mmap`, System V `shmget`), ou des fichiers mappés (`mmap`).
- Ces variables vivent donc dans une **zone mémoire commune** accessible par plusieurs entités.

Métaphore : un **tableau blanc dans le couloir** où tous les élèves (processus) peuvent écrire/effacer.


## Résumé

- **Locales** → créées/détruites à chaque fonction, visibles uniquement dedans, stockées dans la pile.
    
- **Propres (privées)** → globales/statics d’un processus, persistent toute sa vie, pas visibles aux autres processus.
    
- **Partagées** → accessibles à plusieurs threads (automatique) ou à plusieurs processus (via mémoire partagée).

--- 

### Next Question : Expliquer les contraintes de Dekker et Dijkstra

 Dekker et dijkstra sont les types qui ont permis l'invention du sémaphore 

C'est deux types là se penchent sur le problème de l'exclusion mutuelle, il faut que leurs algorithmes garantissent que deux processus veulent accéder à une ressource critique, un seul peut y accéder à la fois 

Y a trois problèmes majeures qu'ils faut à tout prix éviter quand on fait des algoritmes de parrallelisme / de synchronisation : 
- Deadlock, une opération qui bloque tout, le système est figé 
- la Starvation / la famine , un  processus n'est jamais servi 
- le busy waiting qui fatigue le processus alors qu'il n'est censé qu'attendre son tour 


Un peu d'histoire donc : 

#### Dekker  arrive sur la scène en 1960 

lui il propose un premier algoritme d'exclusion mutuelle logicielle pour 2 processus, sans aide matérielle (on appuie pas sur un boutton ou quoi)
Il utilise des drapeaux et des attentes actives pour gérer l'exclusion

Il était encore pas mal cet algoritme puisqu'il respecte ces contraintes 
- **Exclusion mutuelle** : jamais 2 processus dans la zone critique en même temps 
- **Pas de famine** : ici c'est chacun son tour, y a pas un des deux qui attend indéfiniment 
- **Pas de deadlock** : y a pas de situation ou les deux processus sont tous deux bloqués 
- **L'algoritme n'est pas raciste** : si un processus est plus lent que l'autre, il rentre quand même 

MAIS, dans cet algoritme là, on a du busy waiting, de l'attente active 

En deux mots, comment fonctionne l'algoritme ? 

**Comment ?**

- Chaque processus a un drapeau `want[i]` indiquant son intention.
    
- Une variable `turn` décide à qui est le tour en cas de conflit.
    
- → Si les deux veulent entrer, `turn` force l’un à patienter et laisse l’autre passer.

- des **drapeaux booléens** (chaque processus dit "je veux entrer"),
    
#### Dijkstra arrive dans les années 1965 

lui il arrive et il est pas très happy de la compléxité à mettre en place le bail de Dekker 
donc c'est **CETTE PERSONNE QUI INVENTE LES SEMAPHORES**, qui sont plus simples à utiliser 
et qui apportent les bienfaits suivants : 

- **Les opérations sont atomiques** 
- **Pas de pertes de signaux** : si un processus fait `V()` et qu’un autre attendait sur `P()`, celui-ci sera réveillé.
- **Bloquant sans busy waiting** : un processus en `P()` peut être suspendu (et pas boucler inutilement).
- **Permet d'appliquer à plus de deux signaux**
- **Géré par le système** : le fait de laisser cette responsabilité au noyau (à un tiers) rend la chose moins complexe à implémenter


Là où Dekker avait 20 lignes compliquées pour 2 processus, Dijkstra a un objet simple qui marche pour **N processus**


## Métaphore commune

- **Dekker** : imagine 2 élèves qui veulent partager un tableau sans surveillant. Ils bricolent des règles :
    
    - lever la main, vérifier qui est en train d’écrire, attendre si c’est pas son tour…
        
- **Dijkstra** : au lieu de ce bazar, on engage un **surveillant** (le sémaphore) qui donne **un seul jeton**.
    
    - Celui qui a le jeton écrit. Quand il a fini, il rend le jeton.
        
    - C’est plus simple, et ça marche pour toute la classe (N élèves)


----

### Next question : Expliquer l'algorithme de la boulangerie 

alors les sémaphore c'est beau, mé avant ça, c'était la fête à la saucisse, on avait tout plein de gaillards qui s'amusaient à inventer des algoritmes dans tous les sens et à partir de maintenant on ne va faire plus que ça mon loulou 
On va voir ensemble 5 algoritmes de gestion en commençant paaaaar : 

**L'algoritme de la boulangerie / Lamport**

il pop en 1974 
dans l'idée l'algoritme tient bien son nom parce qu'il imite le fonctionnement de l'attente dans une boulangerie 

à savoir qu'ici on est encore dans l'exclusion mutuelle, la boulangerie n'a qu'un seul cassier, la ressource critique n'admet qu'un seul processus à la fois mais peut avoir une longue file d'attente 

DONC COMMENT CA MARCHE CETTE HISTOIRE ? 

ça fonctionne d'une manière similaire à un système de ticket dans une boulangerie ducoup : 

t'arrives dans la boulang, d'autres personnes sont déjà présentes avec un ticket, tu tires un ticket, et tu attend gentiment ton tour, celui qui a le plus petit numéro passe en premier 

donc je répètes avec plus de mots : 
#### **Attribution d'un numéro de ticket :**

- Chaque processus prend un numéro qui est supérieur à tous les numéros actuellement en circulation. Ce numéro est utilisé pour déterminer l'ordre d'entrée dans la section critique.
    
- Si deux processus prennent le même numéro, un mécanisme de "brisement d'égalité" est utilisé : on compare les identifiants des processus pour décider de l'ordre.

#### **Entrée dans la section critique :**

- Un processus peut entrer dans la section critique uniquement si son numéro est le plus petit parmi ceux des processus qui souhaitent entrer dans la section critique.

#### **Sortie de la section critique :**

- Après avoir terminé dans la section critique, le processus remet son numéro à zéro ou à une valeur indiquant qu'il ne souhaite plus entrer dans la section critique. Cela permet aux autres processus d'avancer.

voilà cet algoritme permet d'empêcher la famine, même si tu dois attendre longtemps, tu sais que viendra le moment ou tu pourra passer 

un des problèmes de cet algoritme c'est que l'attribution des numéros n'est pas atomique, c'est à dire que deux processus ou plus même peuvent choper le même numéro, cela arrive notamment si l'éxecution d'un processus est plus rapide que l'autre 

dans ce cas là, on prend celui qui a le plus petit id de processus PID 

MAIS MAIS MAIS MAIS, ce n'est que la solution de dernier recours puisque avant ça on a quand même une protection qui fait en sorte que les processus les plus lents puissent prendre leurs numéros tranquillou bilou

pour ça on a deux variables dans l'algorithme, 
un numéro ça maintenant tu sais à quoi il sert mon grand 
ET 
un booléen qui indique une intention de prendre un numéro, ce booléen on va l'appeler le choix 

ce choix est mis a true avant de prendre un numéro et remis à false après avoir pris le numéro, 
et ce booléen empêche qui conque de prendre un numéro en attendant 
les processus sont conscients de si quelqu'un est déjà en train de prendre un numéro et ducoup il attendent la fin de celui ci

métaphoriquement c'est comme dire que dans la boulangerie, 

une vielle dame marche lentement vers le distributeur de tickets, derrière elle un jeune garçon bcp plus rapide veut en prendre un aussi, mais il a vu la dame et comme il est bien élevé et gentleman, il attend que la dame prenne son ticket avant de prendre le sien 

voici un pseudo code de l'algoritme qui montre tout ce que je viens de dire 

choix[i] = true;
numero[i] = 1 + max(numero[0..N-1]);   // prend le ticket max + 1
choix[i] = false;

for (j = 0; j < N; j++) {
    // attendre que le processus j ait fini de choisir
    while (choix[j]) {}

    // attendre si j a un ticket plus petit (ou égal mais avec PID < i)
    while (numero[j] != 0 &&
          (numero[j] < numero[i] || (numero[j] == numero[i] && j < i))) {}
}


Le plus gros problème de l'algoritme ici c'est qu'on a du busy waiting 


--- 

### Next question : Expliquer l'algoritme Concurrent Reading While Writing 

Cet algoritme aussi surnommé  le **CRWW** a été crée par la même personne que la boulangerie, aka leslie LAMPORT 

Ici, on est plus dans le cas d'exclusion mutuelle, ici, on essaye de résoudre la problématique d'écrire et de lire en même temps sur une donnée partagée, donc on dit implicitement que plusieurs processus vont avoir accès à la même ressource 

alors par définition, ça ne pose aucun problème d'avoir plusieurs lecteurs puisqu'ils ne modifient pas la donnée en elle même, 
mais plusieurs écrivains la ça pose problème

donc c'est là que cet algoritme intervient, il va permettre : 
- un accès concurrent entre plusieurs lecteurs 
- MAIS 
- un accès exclusif pour un seul écrivain 




je répète en plus long 

on est ici dans un système concurrent et parrallèle, donc c'est possible que plusieurs processus doivent avoir accès à une ressource en particulier en même temps en lecture et écriture 
il faut donc assurer la cohérence et l'integrité des données 

donc pour éviter des problèmes de consistance, on utilise le CRWW, qui permet des lectures et des écritures concurrentes, tout en assurant que les lecteurs obtiennent une vue cohérente des données, même si ces données sont en cours de modification par un écrivain.

DONC, pour mener son rôle à bien 
l'algoritme à besoin de séparer les opérations de lecture et d'écriture, tout en permettant à plusieurs lecteurs d'avoir accès aux données, en même temps qu'un écrivain est en train d'écrire 
sans se marcher les uns sur les autres 

#### 1. **Structure des données**

L'algorithme utilise plusieurs copies (versions) des données partagées pour permettre aux lecteurs d'accéder à une version stable pendant qu'un écrivain peut travailler sur une autre version.

#### **Opérations de lecture et d'écriture**

- **Écriture** : Lorsqu'un processus écrivain veut modifier les données, il écrit dans une nouvelle copie (ou version) des données. Une fois l'écriture terminée, cette nouvelle version est marquée comme la version "courante", et les anciennes versions peuvent être supprimées ou archivées.
    
- **Lecture** : Les processus lecteurs accèdent à la version courante des données. Si un lecteur commence à lire pendant qu'un écrivain est en train de modifier les données, le lecteur peut soit lire l'ancienne version des données (jusqu'à ce que la nouvelle version soit prête), soit être notifié que les données sont en cours de modification et attendre que l'écriture soit terminée.

#### 3. **Synchronisation**

La synchronisation entre les lecteurs et les écrivains est assurée par des mécanismes comme les **verrous de lecture/écriture** ou des **indicateurs de version** :

- **Verrous de lecture/écriture** : Un verrou de lecture/écriture permet à plusieurs lecteurs d'accéder simultanément à une donnée, mais limite l'accès à un seul écrivain à la fois. Un lecteur peut accéder à la donnée tant qu'un écrivain n'est pas en train de la modifier, et inversement.
    
- **Indicateurs de version** : Chaque version des données est associée à un indicateur ou un numéro de version. Les lecteurs peuvent vérifier cet indicateur pour s'assurer qu'ils accèdent à une version cohérente des données. Si l'indicateur change pendant une lecture, cela indique que l'écriture est en cours, et le lecteur peut décider d'attendre ou de réessayer.

Petit exemple illustratif mon loup 

on va partir d'un système, pas forcément un ordinateur hein, qui a plusieurs lecteurs, 
on va dire plusieurs capteurs de température (lecteurs) qui lisent la température d'une pièce commune (ressource visée), et on a un thermostat qui lui peut modifier la température de cette pièce (écrivain)

Voilà comment pourrait fonctionner ce système : 
1. Ecriture : le thermostat ajuste la température. Pendant cette opération, il écrit la nouvelle température dans une nouvelle version de la donnée sans toucher à la version actuellement lue par les capteurs, il fait une copie quantique et magique de la pièce physique 
2. Lecture : Pendant ce temps, les lecteurs eux ont conscience que la température de la pièce est en train de changer mais il vont pouvoir la lire uniquement celle ci finie, ils ne sont pas éjectées de la pièce pour autant, ils n'ont qu'à attendre et lire l'ancienne température le temps que le thermostat ait fini. Le thermostat quand il aura fini remplacera la pièce avec sa pièce magique et ainsi les capteurs auront accès à la nouvelle température 
3. **Synchronisation** : Si un capteur commence à lire pendant que le thermostat ajuste la température, il continue de lire l'ancienne valeur jusqu'à ce que la mise à jour soit terminée. Ensuite, il passe à la nouvelle version.


**Avantages du CRWW**
- **Concurrence accrue** : Plusieurs lecteurs peuvent lire les données en même temps, même lorsqu'un écrivain est actif, ce qui augmente l'efficacité du système.
    
- **Consistance garantie** : Les lecteurs obtiennent une vue cohérente des données, car ils accèdent à une version stable, tandis que les modifications sont apportées à une autre version.
    
- **Flexibilité** : L'algorithme est adaptable à différents types de systèmes où la concurrence est élevée, notamment dans les bases de données et les systèmes de fichiers distribués.
### Inconvénients

- **Complexité de gestion** : La gestion des différentes versions des données peut être complexe, notamment en ce qui concerne la mémoire et la synchronisation.
    
- **Latence** : Dans certains cas, les lecteurs peuvent devoir attendre la fin d'une opération d'écriture, ce qui peut introduire une latence.

Ok c'est bon là, on a l'idée générale du bazar, 
et si on rentrait un peu dans le gras 
on remplace des mots par des variable hein 
t'en dis quoi mon loup 

on va introduire quelques variables mais on va voir qu'elles ne sont pas suffisantes 
tout l'enjeu ici c'est de prévenir correctement le/les lecteur d'une modification de données par un ou plusieurs écrivains

accroche toi 

ok, en premier on regarde du côté de l'écrivain et on va construire un pseudo code en même temps : 

- **rdrap** : booléen pour les écrivains, ils la mettent à true quand ils sont en train d'écrire, elle permet de : 
	- garantir l'exclusion mutuelle, un autre écrivain qui veut écrire vérifie ce booléen 
	- va servir aux lecteurs qui au moment de lire regardent si un écrivain est déjà en train d'écrire 
- **Un switch binaire (0 et 1)** qui bascule à chaque fin d'écriture (sert à détecter si une écriture complète est passée)

![[Pasted image 20250828123937.png]]

c'est tout pour le moment, ça peut paraître comme étant assez pour gérer le CRWW mais on va voir que y a un piti soucis 


donc est ce que c'est suffisant pour que le lecteur sache s'il a la dernière version de la donnée ????
Réponse : NAN 

Voici un cas qui pose problème : JE SUIS LE LECTEUR 

![[Pasted image 20250828123641.png]]

Je commence à lire et je vérifie si quelqu'un est en train d'écrire = nan rdrap est a false , ok great j'ai la bonne version du document pour le moment 
je vérifie aussi le switch avant de commencer pour voir si à la fin de ma lecture, une écriture entière est passée 
Hop le switch est à 0 je garde ça de côté pour le moment 
Plip plop je lis tranquillement 
`Sous le manteau, je ne le vois pas mais deux écrivains passent`
`ça veut dire que le switch a toggle deux fois 0 à 1, puis 1 à 0`
`Ils ont tous les deux finis donc le rdrap est à false`
AHHHH j'ai fini ma lecture, il est temps de regarder si le document est tjrs à jour, pour ça je regarde si un écrivain est actuellement en train d'écrire, rdrap à false donc non pas d'écrivain en ligne de mire 
et 
oui pas d'écrivain mais peut être qu'il y en a un qui est passé et il est déjà reparti 
je regarde donc aussi la valeur du switch, il est à 0 comme au début
donc je peux en déduire que la donnée est bonne et qu'il n'y pas eu d'écriture 

AIEEEE faux archi faux 
il se plante le doigt dans l'oeil l'ami 


le pseudo code qui traduit le comportement d'au dessus ressemble à ça : 
```javascript

// 1) Boucle "essayer/valider", recommencer si perturbé
do {
    sdrap = rdrap;            // snapshot : y avait-il un writer au début ?
    Sswitch = switch;     // snapshot : valeur du switch au début

    [ SECTION CRITIQUE LECTURE ]   

// 2) Tester si j'ai été perturbé ; sinon je sors de la boucle
} while (
    rdr || sdr             // (Cas 1) j’ai chevauché une écriture (writer actif au début ou à la fin)
    || (switch != Sswitch) // (Cas 2) une écriture complète s’est déroulée pendant ma lecture
    
);
```

Pour régler le soucis d'écrivain pairs on va ajouter deux variables nouvelles : 
deux tableaux 
un tableau pour le lecteur il va s'appeler le **LECT**
et 
un tableau pour l'écrivain, il va s'appeler le **ECR**


LECT : tableau classique, c'est une case par lecteur 
ECR : C'est la même chose, c'est une copie du LECT 

donc LECT[i] contient un lecteur et ECR[i] contient le même lecteur 

ces tableaux vont servir de marqueur de correspondance entre les deux entités 
je m'explique 


On va métaphoriser le comportement de ces variables 
les deux variables sont désormais un chateau de sable 
chaque lecteur a son propre chateau de sable
le lecteur est de nature destructrice et il va constamment detruire son château 
tandis que 
l'écrivain lui il protège et répare, il va donc réparer les château des lecteurs 


au début de chaque lecture le lecteur va détruire son château de sable 
et il va partir faire sa lecture plus loin 
pendant ce temps l'écrivain lui il passe à côté du chateau, et il peut pas s'en empêcher de le réparer 

le lecteur quand il va revenir il va voir que son château a été réparé et donc il peut en déduire qu'un écrivain est passé par là 

il va donc recommencer la lecture et redétruire le chateau de sable 

si en revenant le chateau est tjrs cassé, le lecteur sait que personne n'est venu ecrire sur sa plage 



voilà ce que ça donne en pseudo code 
**COTE ECRIVAIN**
```javascript
rdrap = true;                 // annonce : "j’écris"

[ SECTION CRITIQUE ÉCRITURE ]  // 1 seul writer à la fois

switch = !switch;           // j’inverse le switch pour signaler "une écriture complète est passée"
rdr = false;                // je n’écris plus

for (j = 0 .. n-1) {        // pour chaque lecteur dans le tableau je regarde
    if (lect[j] != ecr[j])  // si le lecteur a cassé son chateau
        ecr[j] = lect[j];   // je répare le chateau
}

```


**COTE LECTEUR**

```javascript
do {
	lect[i] = !ecr[i];    // le lecteur casse son chateau
	do {
	    sdr = rdr;            // snapshot : y avait-il un writer au début ?
	    Sswitch = switch;     // snapshot : valeur du switch au début
	
	    [ SECTION CRITIQUE LECTURE ]   
	
	} while (
	    rdr || sdr             // vérifie si j’ai chevauché une écriture (writer actif au début ou à la fin)
	    || (switch != Sswitch) // vérifie une écriture complète s’est déroulée 
	);}

while ((lect[i] == ecr[i])) // vérifie si un écrivain à réparé son chateau
	
```


ok voilà je pense qu'on est tout bon 

tout les cas sont gérés 

voyons ensemble trois cas et regardons ce qu'il se passe 

![[Pasted image 20250828144900.png]]

ici c'est simple 
le lecteur va tester rdrap et va voir qu'il y a en ce moment même un écrivain dans la zone 
la lecture va alors recommencer tant que l'ecrivain est la 
ici pas besoin d'autres variables
la perception de l'écrivain se fait au début de la boucle 

![[Pasted image 20250828145029.png]]

ici c'est grâce au switch que le lecteur va comprendre que la zone a été modifié, le lecteur rentre avec un switch à 0 et resort avec un switch à 1, il se rend compte que qqn est venu écrire 
rdrap ne sert pas ici puisque le lecteur rentre a false et sort à false

DERNIER CAS Réparé mtn 

![[Pasted image 20250828145254.png]]

rdrap ne sert à rien puisque false au début et false à la fin 
switch pareil puisque même état en entrée et en sortie 
MAIS 
LECT et ECR seront égaux, ce qui laisse dire au lecteur qu'un écrivain y a touché 

--- 

### Next question : Expliquer l'algoritme de morris

okay boi, troisième algoritme à voir, le CRWW était le plus dur je pense, et j'espère aussi 

Algogo du poto morris, il est moins connu que les deux autres qu'on vient de voir 
pareil hein, il sert à gérer la synchronisation concurrente 

c'est un peu un système amélioré du dekker avec ses deux drapeaux `want[i] et turn`

cet algoritme est multiprocessus et c'est le premier qui permet plusieurs processus en même temps dans la section critique

ici quelque chose change quand même 
on a des états transitoires entre le fait d'attendre et le fait d'être dans la section critique 

et ça ressemble à ça : 

![[Pasted image 20250828152429.png]]

c'est un peu comme en boîte de nuit, tu rentres pas direct dans la boîte tu dois d'abord passer dans un SAS, séparé par deux portes (A et M)

les portes A et M sont en réalité des sémaphores, et donc sur chaque porte tu as un compteur

ok alors comment ça se passe

Si A = 1, la porte est ouverte et A=0 , la porte est fermée
SI M = 1, la porte est ouvert et M=0, la porte est fermée 

on a aussi B, qui est un sémaphore technique pour protéger les incréments/décréments sur **NA et NM**

NA est un compteur qui compte le nombre de processus qui font la file devant A 
et 
NM est un compteur qui compte le nombre de processus qui font la file devant M


donc rapide exemple de comment ça se passe avec 3 processus (P1,P2,P3)

état des variables au tout début 

```
na = 0   // file A vide
nm = 0   // file M vide
a = 1    // porte A ouverte
m = 0    // porte M fermée
```

### Étape 1 : P1, P2 et P3 arrivent à la porte A

- P1 → `na = 1`
    
- P2 → `na = 2`
    
- P3 → `na = 3`  
    → Tous attendent dans le **SAS**.
### Étape 2 : P1 passe dans la file M

- `nm = 1`, `na = 2`.
    
- P1 attend la libération de M → il finit par passer dans la **section critique**.
### Étape 3 : P2 suit

- Quand P1 libère M, P2 prend sa place.
    
- `nm = 1`, `na = 1`.
    
- P2 est maintenant dans la **section critique**.

### Étape 4 : P3 suit

- Quand P2 sort, P3 entre.
    
- `nm = 1`, `na = 0`.
    
- Comme `na = 0`, la porte A est **fermée** → plus aucun nouveau processus ne peut entrer tant que le SAS n’est pas vidé.

### Étape 5 : Quand P3 sort

- `nm = 0`.
    
- Comme `nm = 0`, on rouvre la porte A (`a = 1`).
    
- De nouveaux processus peuvent entrer dans le SAS.

 
je l'aime pas du tout cet algoritme de con la, rien est clair 

bon je refais avec du pseudo code 
```javascript
int na = 0 
int nm = 0 
a = 1   // porte A ouverte 
m = 0   // porte M fermé
b = 1   //


P(b){               //1
	na = na + 1;    //2
	V(b)            //3
}
P(b){               //4 
	na = na - 1     //5
}
P(a){               //6 
	nm = nm + 1     //7
}

if(na == 0){        //8
	V(b)            
	V(m)            
}
else{               //8
	V(b)
	V(a)
}
P(m){                //9 
	nm = nm -1        //10 
}
// SECTION CRITIQUE
if(nm == 0){       //11
	V(a)
}
else{
	V(m)
}
```


//1 on bloque b en le mettant à 0 pour assurer l'atomicité sur na 

//2 on incrémente na de 1 pcq y a un processus devant A 

//3 on remet b a 1 

comme A est ouvert, le processus passe la porte A et se retrouve dans le SAS

//4 on bloque b à 0 

//5 on vient décrémenter la file d'attente de A et donc na = 0 

//6 on vient bloquer la porte A car na= 0, plus aucun processus ne passe tant que le SAS n'est pas vide 

//7 on incrémente la file d'attente devant M pcq mtn on a un processus qui attend là 
// on ne libère pas b tout de suite, on a besoin que personne ne touche à la file d'attente avant la suite

//8 on fait un checkup rapide des files d'attente : 
- Si y a plus personne devant A, 
	- on peut ouvrir à ceux qui sont dans le SAS devant M et on met M à 1, on ouvre la porte tout en gardant A fermée 
	- On libère B et on le mets a 1 
- Si il y a encore des processus devant A : 
	- on laisse M fermé et on réouvre A permettant aux autres processus d'intégrer le SAS
	- on libère b , on le met à 1 

le procesus entre gentillement dans la section critique 

//9 on bloque la porte M

//10 on met à jour la file d'attente 

//11 on fait de nouveau un checkup des files d'attentes : 
- Si on a plus personne devant M , on réouvre A et on garde M fermée pour faire rentrer les nouveaux dans le SAS 
- Si on a encore du monde devant M, on réouvre la porte M et on laisse rentrer un autre processus dans la zone critique 


je vois pas vraiment l'interêt de ce méchanisme de porte là mais bon soit 

il faut sachez que cet algo admet deux faiblesses : 
- il est fait pour Fonctionner en FIFO mais ne peut pas garantir que le premier arrivé est vraiment le premier a rentrer en zone critique
- de la coule un leger risque de famine, Un processus plus rapide pourrait passer en section critique et revenir dans la file « na » avant même que tous les processus de cette zone n’aient quitté cette file d’attente

---

### Next question : Expliquer l'algorithme de courtois 

ok il me reste plus que deux algoritmes, on est dans la dernière ligne droite mon coco 

ok avec cet algoritme c'est de nouveau un algo avec des lecteurs et des écrivains 
à la différence de CRWW 
il ne va pas autoriser des lecteurs et des écrivains en même temps
c'est soit un écrivain, soit pleins de lecteurs ou un seul 

cet algoritme fonctionne avec des sémaphores , alors que CRWW lui fonctionnait uniquement avec des variables plus classique 

on en a deux : 
- mutex - sémaphore binaire qui protège l'accès des rédacteurs 
- mutlect -  sémaphore qui protège la variable `nblect` (compte de lecteurs).
- nblect - compteur du nombre de lecteurs actuellement en train de lire.

alors comment fonctionne l'algoritme ? 

pseudo code côté Lecteurs 

```C
P(mutlect){
	nblect++
	if(nblect==1){
		P(mutex)
	}
	V(mutlect)
}

// SECTION CRITIQUE 

P(mutlect){
	nblect-- 
	if(nblect==0){
		V(mutex)
	}
	V(mutlect)
}

```

pseudo code côté Redacteurs 

```C
P(mutex)

// SECTION CRITIQUE

V(mutex)
```


celui là est archi simple à comprendre j'ai limite pas envie d'expliquer 
mais jvais quand même le faire pcq jsuis gentil: 


**on va commencer côté redacteurs :** 
Je suis rédacteur, je fais ma demande de clé (primitve proberen) , soit elle est déjà prise par un écrivain ou un ou plusieurs lecteurs, dans ce cas là j'attend juste que les gens redonnent la clé, et la j'ai plus qu'à prendre la clé pour aller écrire bloquant par la même occasion l'accès à tout le monde restant 

et en sortant je rend la clé of course 

**côté lecteurs** : 
même principe sauf que là c'est uniquement le premier lecteur qui bloque le mutex pour les écrivains en rentrant et le dernier lecteur qui libère le mutex en sortant laissant la place aux rédacteurs 


Métaphore quand même on est pas des monstres 

Imagine une **bibliothèque** :

- `nblect` = combien de personnes lisent en ce moment dans la salle.
    
- `mutex` = clé de la porte de la salle.
    
- `mutlect` = clé du cahier d’inscription pour compter qui lit.
    
- Si un lecteur arrive et c’est le **premier** → il ferme la porte à clé pour que personne ne vienne écrire (modifier les livres).
    
- Les autres lecteurs peuvent entrer tant que la porte est déjà fermée.
    
- Quand le dernier lecteur sort → il rend la clé → la porte se rouvre → les rédacteurs peuvent entrer et écrire.
    
- Le rédacteur, lui, prend directement la clé de la porte → il bloque tout le monde jusqu’à ce qu’il ait fini d’écrire.



**Défaut de l’algorithme de Courtois:**

S’il y a beaucoup de lecteurs et qu’il y en a 1 qui a réussi à passer alors tous les autres le suivront et c’est seulement le dernier qui va ouvrir la porte pour les rédacteurs.

Donc le rédacteur peut être en “famine”(pas définitivement) mail il peut attendre longtemps s’il y a beaucoup de lecteurs.

---

### Last Question bidy boy : Expliquer l'algoritme de Peterson

toujours la même, exclusion mutuelle entre 2 processus pour une ressource partagée 
c'est un peu la même chose que Dekker, pas de sémaphore ici, juste des variables de contrôle 

deux variables plus exactement, deux flag (un par processus : flag[0] et flag[1]) et un turn 

le flag est utilisé par les processus pour dire, je veux entrer en zone critique, 
et la variable turn indique le tour à qui que c'est de rentrer dans la zone critique 


ah jlai pas dit mais c'est deux processus uniquement 
comment ça marche 
j'ai `i` le 1er processus et `j` le 2ième processus 
`i` veut rentrer 
donc il met flag[i] a `True`
et il met `turn = j` 
`i` est galant et laisse la place à `j` si jamais il veut rentrer avant lui 
`i` doit alors attendre un signe explicite de `j` pour entrer 
voici les signes 
- `j` sort de la section critique est mets son flag[j] a false 
- `j` aussi veut rentrer mais il est galant aussi donc il remet  `turn = i`, et là `i` n'insiste pas plus et il y va 

`i` rentre dans la section critique et en sortant il remet son flag[i] a `false` 

PSEUDO CODE c'est parti 

```C
// Protocole d’entrée
flag[i] = true;        // je veux entrer
turn = j;              // je laisse le tour à l’autre
while (flag[j] && turn == j) {
    // j’attends poliment
}

// SECTION CRITIQUE 


// Protocole de sortie
flag[i] = false;       // je ne veux plus entrer
```
