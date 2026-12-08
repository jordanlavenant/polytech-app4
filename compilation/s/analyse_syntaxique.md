# Analyse syntaxique

Transformer cette liste de token, en **arbres**

Puis l'analyse sémantique prend l'arbre et applique toutes les annotations

Puis on prend ces arbres, et on génère le code.

## Structure

```cpp
struct Node {
    int type; // enum
    int value; // Si type = ND_CONST
    std::string ident; // Si type = ND_ID<ENT

    // Bonus
    int line;
    int column; // Optionnel

    // Arbres
    int nb_child; // Combien d'enfants pour ce noeud-là
    std::vector<Node> childs;
}
```

## Fonctions

### Constructeurs

    Node node(int type) {}

> Initialise le `type`, du Node via le **token courant**, donc on peut transférer les data sur le **Node** (notamment le numéro de la ligne de `current.line`)

    Node node_v(int type, int valeur) {}

> Initialise le `type`, et la valeur via le **token courant**

    Node node_i(int type, std::string) {}

> Initialise le `type`, et l'identificateur via le **token courant**

    Node node_1(int type, Node child1) {}

> Initialise le `type`, et affecte **1 enfant**

    Node node_2(int type, Node child1, Node child2) {}

> Initialise le `type`, et effecte les **2 enfants**

    add_child(Node parent, Node child) {}

> Ajoute un enfant `child` au noeud `parent`

## Même énumération ?

Pourquoi ne pas utiliser la même énumérations pour le `type` entre `Token` et `Node` ?

- Différence entre `3 - 1` et `-5`, ici le `-` n'a pas la même fonction.
- Différence entre `4 * 3` et `*a`, ici le `*` n'a pas la même fonction

> Il faut clairement **séparer** les 2 énumrations pour `Token` et `Node` !

## Exemples de Node et spécificités

- `ND_CONST` : aura une **value**
- `ND_NEG` : négation et aura **1 enfant**

## Pipeline (pseudo code appels)

### main

    void main() {
        ... // (paramètres, affichages, autre truc)

        init(...); // Initialisation de l'analyseur lexical
        //

        while (current.type != TOK_EOS) {
            gencode();
        }

        //
    }

> `gencode()` va renvoyer des blocs de code, correspondant aux arbres en entrées.

### gencode

    void gencode() {
        Node A = anasem(); // Donner le prochain arbre annoté (sémantique)
        ... // Compiler l'arbre sous forme de code machine
    }

### anasem

    Node anasem() {
        Node A = anasynt(); // Donner le prochain arbre (syntaxique)
        ... // Des choses
        return A; // Arbre annoté
    }

### anasynt

Fonction qui **fabrique l'arbre**

    Node anasynt() {
        ... // Fabrique l'arbre en fonction des tokens reçu par l'analyseur lexical
        return A;
    }

## Peudo code

### Analyse syntaxique `anasynt()`

#### Initialiser des grammaires

`A` $\rightarrow$ `aB`

`B` $\rightarrow$ `bA` | $\epsilon$

`A` $\rightarrow$ `aB` $\rightarrow$ `abA` $\rightarrow$ `abaB` $\rightarrow$ `aba`

Donc si je commence avec un `A`, si je fais des réécritures avec des règles que je peux appliquer. Donc à chaque fois que je produis un `a`, je peux soit produire un `b`, soit rien $\epsilon$. Et on terminera toujours par un `a`.

- **majuscules** sont des règles **non terminaux**
- **minuscules** ils sont **terminaux**

##### Exemple de grammaire

- `A` $\rightarrow$ `0 | 1 | 2 | ... | 9`
- `B` $\rightarrow$ `A` + `A` | `A` - `A` | `A`

> Addition de 2 chiffres **ou** soustraction de 2 chiffres **ou** chiffre

- `A` $\rightarrow$ `0 | 1 | 2 | ... | 9`
- `B` $\rightarrow$ `A` + `B` | `A` - `B` | `A`

> Décrire **plusieurs opérations** imbriqués

##### Règles

- **Expression** : Quelques chose qui **a** une valeur (tout ce qui est mathématiques), mais on ne connaît pas forcément la valeur (ajout de la valeur finale de l'expression sur la pile).
- **Instruction** : Quelques chose qui **n'a pas** de valeur (aucun ajout final sur la pile).

---

**Fonction**

`F` $\rightarrow$ `I`

> Une fonction contient une unique instruction

---

**Instruction**

`I` $\rightarrow$ `E ';'`

`1 + 2` est une **expression** mais `a = 1 + 2` est aussi une **expression**

Par contre `a + 1 + 2;` devient une **instruction**

> Une instruction contient une **expression** et un **point-virgule**

---

`drop` $-$ `E`

- `E` renvoie un arbres expression, qu'il faut transformer en noeud instruction

---

`debug` $-$ `E`, donc `debug 3 + 4 * 5;` affichera $23$

- On ajoute le mot-clé (instruction) `debug E ';'`, ainsi :

---

Chaque bloc donne u n **sous-arbre**

- Blocs : `{` `I*` `}`

On a donc un noeud `bloc` dans notre arbre, et chaque enfant est un noeud `I`.

`bloc` $-$ $n$`I`

---

Déclaration de variables

`I` $\rightarrow$ `int ident (';' ident)*;`

Ainsi pour déclarer $n$ variables simultanément, on encapsule les declarations dans un noeud `ND_SEQUENCE`.

![noeud séquence et déclarations multiples](../assets/declarations_sequence.png)

---

**Expression**

`E` $\rightarrow$ `P`

> Une expression s'occupe des **prefixes**

---

**Préfixe**

`P` $\rightarrow$ `-P | !P | S`

> Opérations prefixes (récursions si plusieurs préfixe d'affilé, genre `!!a`)

- `!P` : `moins unaire - P`
- `!P` : `neg log - P`

---

**Suffixe**

`S` $\rightarrow$ `A`

> Opérations suffixes

---

**Atomique**

`A` $\rightarrow$ `const | '(' E ')' | ident`

Une expression entre **parenthèses** est également un **atome**

_Exemple_

`1 + 2 - 3` $\leftrightarrow$ `1 + (2 - 3)` $\leftrightarrow$ `1 + -1` $\leftrightarrow$ `0`

---

Ainsi, chaque **règles correspond une fonction** qui fait l'analyse de cette règle, qui doit respecter un **contrat** _(doit respecter ce qu'elle prend en paramètre)_, et renvoie un **arbre**.

Si le contrat n'est **pas rempli**, il doit y avoir une **erreur fatale** _(exemple : il devait y avoir une parenthèse fermante mais y avait pas)_

```
Node F(...) {
    return I();
}
```

```
Node I(...) {
    if (check(TOK_DEBUG)) {
        Node e = E();
        accept(TOK_SEMICOLON); // Manger le token ";"
        return node_1();
    }

    if (check(TOK_O_ACCOLADE)) {
        Node n = node(ND_BLOCK);
        while (!check(TOK_C_ACCOLADE)) {
            add_child(n, I());
        }
        return n;
    }

     if (check(TOK_INT)) {
        Node n = node(ND_SEQUENCE);
        accept(TOK_IDENT);
        add_child(N, node_i(ND_DECL, last.ident));
        while (!check(TOK_SEMICOLON)) {
            accept(TOK_COLON);
            accept(TOK_IDENT);
            add_child(N, node_i(ND_DECL, last.ident));
        }
        return n;
    }

    // Ajouter le noeud drop au-dessus
    Node e = E(); // Parser le contenu de E
    accept(TOK_SEMICOLON); // Manger le token ";"
    return e;
}
```

Sans priorité des opérations

```
Node E(...) {
    Node a1 = P();
    while (isOpbinaire(current)) {
        int op = current.type;
        next();
        Node a2 = P();
        a1 = node_2(opToNode(op), a1, a2);
    }
    return a1;
}
```

Avec priorité des opérations

```
Node E(...) {
   return EE(0);
}
```

_Exemple de tableau des valeurs de priorités (struct) :_

```
OP = [
    ...
    {
        token: TOK_MUL;c
        priority: 7;
        associativity: 1;
        nd: ND_MUL;
    },
    {
        token: TOK_ADD;
        priority: 6;
        associativity: 1;
        nd: ND_ADD;
    },
    {
        token: TOK_EQUALS;
        priority: 1;
        associativity: 0;
        nd: ND_ASSIGNEMENT;
    },
    ...
]
```

| Priorité | Symboles          | Associativité |
| -------- | ----------------- | ------------- |
| 7        | `*` `/` `%`       | 1             |
| 6        | `+` `-`           | 1             |
| 5        | `<` `>` `<=` `>=` | 1             |
| 4        | `==` `!=`         | 1             |
| 3        | `&&`              | 1             |
| 2        | `\|\|`            | 1             |
| 1        | `=`               | 0             |

```
Node EE(int pmin) {
    Node a1 = P();
    while (1) {
        op = NULL;
        for (int i = 0; i < nbop; i++) {
            if (OP[i].token == current.type) {
                op = OP[i];
                break;
            }
        }
        if (!op || op.priority < pmin) {
            break;
        }
        next();
        Node a2 = EE(op.priority + op.associativity);
        a1 = node_2(op.node, a1, a2);
    }
    return a1;
}
```

```
Node P(...) {
    if (check(TOK_SUBSTRACT)) {
        Node p = P();
        return node_1(ND_NEG, p);
    }

    if (check(TOK_NOT)) {
        Node p = P();
        return node_1(ND_NOT, p);
    }

    Node s = S();
    return s;
}

```

```

Node A(...) {
    if (check(TOK_CONST)) {
        return node_v(ND_CONST, last.value);
    }

    if (check(TOK_O_PARENTHESIS)) {
        Node e = E();
        accept(TOK_C_PARENTHESIS);
        return e;
    }

    // Pas sûr
    if (check(TOK_IDENT)) { // Identificateur
        return node_i(ND_IDENT, last.ident)
    }


    ... // Autre alternative

    throw Error(); // Renvoie une erreur (contrat non-respecté)

}

```

Finalement, `anasynt()` :

    Node anasynt(...) {
        Node A = F(); // Appel à F
        return A;
    }

#### Table de symbole

[Table de symbole cours](./table_symbole.md)

#### Variables

Discerner **expression** & **instruction** pour le compilateur

_Exemple_

```
{
    int x;
    x = 3;
    {
        debug x; // Affiche 3
        int x;
        x = 5;
        debug x; // Affiche 5
    }
    debug x; // Affiche 3
}
```

Ce programme affiche $3$, puis $5$ et enfin $3$

La portée d'une variable commence au moment de **sa déclaration**, et se termine au moment où le **bloc où elle a été déclarée se termine**.

Pour accéder à une variable, je parcours les **variables actuellement accessible**, **ayant le même nom**, et dont la **portée est la plus interne**.

**La table de symbole** fourni **l'analyse sémantique :** Il doit interpréter les déclarations de variables, et faire les liens entre les déclarations et les utilisations via les **annotations** et la **table de symbole**

Concrètement, on va devoir :

- **Déclaration(s)** `int a, b, c;`
- **Consultations** `a = 5;`
- **Affectations** `a + 3`

> On ne déclarera pas l'initialisation (càd la déclaration et affectation simultanée `int a = 3;`)

On pourrait le faire en créant un noeud `déclaration+affectation` dans l'arbre sémantique (optionnel).

**ou**

L'analyseur syntaxique peut le traduire en :

    int a;
    a = 0;

![initialisation](../assets/initialisation.png)

#### Allocation mémoire

| ---- | --        | --------------------- | --   |
| ---- | --------- | --------------------- | ---- |
| code | statiques | tas                   | pile |

- **Tas :** toute la mémoire qui peut survivre après l'appel d'une fonction
- **Pile :** variables locales (ou fonctions qui libèrent la mémoire à la fin de l'appel)

#### Pile

`1 + a + 3`

| Pile         |
| ------------ |
| -            |
| -            |
| -            |
| _(SP)_       |
| **b**        |
| **a** _(BP)_ |

- `push 1`
- `get 1` (index 1 depuis _BP_ pour récupérer $a$)
- `add 1`

`a = 3`

- `push 3` (const) ou `get _` (ref)
- `dup`
- `set _`

#### Conditionnel

`I` $\rightarrow$ `if` `(` `E` `)` `I` (`else` `I`)?

![arbre_cond](../assets/arbre_cond.png)

```
else if (check(TOK_IF)) {
    // If
    accept(TOK_O_PARENTHESIS);
    node e = E();
    accept(TOK_C_PARENTHESIS);
    node i1 = I();
    Node r = node_2(ND_COND, e, i1);
    // Else
    if (check(TOK_ELSE)) {
        node i2 = I();
        add_child(r, i2);
    }
    return r;
}
```

#### Boucles

##### While

`I` $\rightarrow$ `while` `(E)` `I` `|` `break;`

On rajoute le noeud `ND_LOOP`, et `ND_BREAK`.

```
else if (check(TOK_WHILE)) {
    // While
    accept(TOK_WHILE);
    Node e = E();
    accept(TOK_C_PARENTHESIS);
    Node i = I();

    Node l = node(ND_LOOP);
    Node c = node(ND_COND);
    Node b = node(ND_BREAK);

    add_child(l, c);
    add_child(c, e);
    add_child(c, i);
    add_child(c, b);

    return l;
}
```

##### Do While

`I` $\rightarrow$ `do` `{` `I` `}` `while` `(E);`

##### For

`I` $\rightarrow$ `for` `(` `E1;E2;E3` `)` `I`

```
else if (check(TOK_FOR)) {
    accept(TOK_FOR);
    accept(TOK_O_PARENTHESIS);
    node e1 = E();
    accept(TOK_SEMICOLON);
    node e2 = E();
    accept(TOK_SEMICOLON);
    node e3 = E();
    accept(TOK_C_PARENTHESIS);
}
```

#### Fonctions

Instructions fourni par la machine :

##### `prep <nom_fonction>`

Prepare l'appel de la fonction, et alloue **2 valeurs** sur la pile :

- adresse de `<nom_fonction>`
- adresse de **BP**

##### `call 0`

Jump vers `<nom_fonction>`

Déplace **SP** à la même position que **BP**

Il prend l'adresse de `<nom_fonction>`, et l'a remplace par l'adresse de retour.

Execute la fonction

Puis remet **SP = BP** (si variables locales dans la fonction).

le chiffre après `call` signifie le nombre d'arguments de la fonction, et donc combien de valeurs il faut dépiler après l'appel.

###### `ret`

Restaure **BP** à la valeur avant le `prep` et `call`

Ca dépile les 2 truc de la pile, puis empile la valeur de retour.

---

`F` $\rightarrow$ `int` `ident` `(`

_Paramètres :_ ( `int ident` ( `,` `int` `ident` )\* )?

`)` `I`

Il faut créer le noeud `ND_FUNC`

Il faut pour chaque variable l'ajouter à la **table de symbole**, et lui attribuer le premier numéro disponible.

Dans la méthode `Function()` :

```
// Signature
accept(TOK_INT);
accept(TOK_IDENT);
Node n = node_i(ND_FUNC, last.ident);
Node b = node(ND_BLOCK);
add_child(n, b);
// Paramètres
accept(TOK_O_PARENTHESIS);
while (!check(TOK_C_PARENTHESIS)) {
    accept(TOK_INT);
    accept(TOK_IDENT);
    Node p = node_i(ND_DECL, last.ident);
    add_child(b, p);
    check(TOK_COMMA);
}
add_child(b, Instruction());
return n;
```

---

`S` $\rightarrow$ `A` ( `(` ( `E` ( `,` `E` )\* ) ? `)` )?

Dans la méthode `Suffix()` :

```
Node a = Atomic();
if (check(TOK_O_PARENTHESIS)) {
    Node n = node_1(ND_CALL, a);
    while (!check(TOK_C_PARENTHESIS)) {
        add_child(n, Expression());
        check(TOK_COMMA);
    }
    return n;
}
return a;
```

---

`I` $\rightarrow$ $...$ `|` `return` `E` `;`

```
if (check(TOK_RETURN)) {
    Node n = node_1(ND_RETURN, Expression());
    accept(TOK_SEMICOLON);
    return n;
}
```
