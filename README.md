# Solutions Rustlings

Mes solutions aux exercices [Rustlings](https://github.com/rust-lang/rustlings) pour apprendre Rust.

## À propos

Ce dépôt contient mes solutions actuelles aux exercices Rustlings, un tutoriel interactif pour maîtriser les concepts fondamentaux de Rust : gestion mémoire, ownership, sécurité des types et programmation système.

## Concepts abordés

- Variables et mutabilité
- Structures et implémentations
- Gestion d'erreurs (`Result`, `Option`)
- Traits et génériques
- Ownership et borrowing

J'ai surtout besoin d'exercices pour la partie "Ownership" et "Borrowing" parce que la gestion de la mémoire est la chose la plus différente des autres langages.

Choses intéressantes sur ce langage découvertes pour l'instant : 

 - le pattern matching Scala-like a l'air vraiment bien
 - l'immutabilité par défaut de tout, tant qu'on écrit pas "mut"
 - Le shadowing, je trouve ça plutôt étrange, mais je vois l'idée quand on manipule une donnée petit à petit
 - la syntaxe ".." a l'air de servir à plusieurs choses différentes : les slices et la déstructuration (comme "..." en Javascript)
  - pas d'héritage, et encore moins d'héritage multiple, mais des structs avec des implémentations et des traits. Cool ! C'est une plaie en C++. Composition > Héritage
  - le mot-clé "loop" est malin, ça permet au compilateur faire des vérifications et c'est plus clair.
  - Hâte de me battre contre le compilateur pour le borrowing sur un projet concret


## Utilisation

```bash
git clone https://github.com/YOUR_USERNAME/rustlings-solutions.git
cd rustlings-solutions
rustlings run nom_exercice
```

**Ressources :**
- [Le livre Rust](https://jimskapt.github.io/rust-book-fr/)
- [Rustlings](https://github.com/rust-lang/rustlings)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)