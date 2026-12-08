# Analyse sémantique

## Fonction récursive du parcours `semnode`

```cpp
void semnode(Node N) {
    switch (N.type) {
        case ND_BLOCK:
            begin();
            for (int i = 0; i < N.nb_children; i++) {
                semnode(N.children[i]);
            }
            end();
            break;
        case ND_DECL:
            Symbol s = declare(N.ident);
            s.index = nbvar; // Indexation de la variable dans la table des symboles
            nbvar++;
            s.type = SYM_VARIABLE;
            break;
        case ND_REF:
            Symbol s = find(N.ident);
            if (s.type != SYM_VARIABLE) {
                throw std::runtime_error("variable attendue : " + N.ident);
            }
            N.index = s.index; // Transfert de l'index de la variable dans l'arbre (annotation)
            break;
        case ND_ASSIGNEMENT:
            if (N.children[0].type != ND_REF) {
                throw std::runtime_error("variable attendue : " + N.children[0].ident);
            }
            for (int i = 0; i < N.nb_children; i++) {
                semnode(N.children[i]);
            }
            break;
        default:
            for (int i = 0; i < N.nb_children; i++) {
                semnode(N.children[i]);
            }
    }
}
```

Et finalement

```cpp
Node anasem() {
    Node N = anasynt();
    nbvar = 0;
    semnode(N);
    return N;
}
```

## Fonctions

Il faut compter récursivement le `nombre de variable locale - nombre de paramètres`, puis `resn` ce nombre.

### Fonction `semnode()`

Pour le noeud `ND_FUNC`

```cpp
...
    case ND_FUNC:
        Symbol s = declare(N.ident);
        nbvar = 0;
        semnode(N.children[0]);
        N.nbvar = nbvar - (N.children[0].nb_children - 1);
        break;
...
```

Pour le noeud `ND_CALL`

```cpp
...
  case ND_CALL:
        if (N.children[0].type != ND_REF) {
            throw std::runtime_error("");
        }
        Symbol& s_call = find(N.children[0].ident);
        // TODO: vérifier que la fonction est définie
        for (int i = 1; i < N.nb_children; i++) { // Tous les enfant sauf le premier
            semnode(N.children[i]);
        }
        break;
...
```
