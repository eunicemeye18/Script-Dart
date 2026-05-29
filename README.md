A simple command-line application.
# hello_forge

Script Dart CLI réalisé dans le cadre du Sprint 01 — Programmation Mobile (FORGE).  
Objectif : écrire et exécuter un programme Dart natif depuis un terminal, sans passer par une application Flutter.

## Lancer le script

```bash
dart run bin/hello_forge.dart
# Hello world!
```

## Code source

```dart
void main(List<String> arguments) {
  print('Hello world!');
}
```

### Explication ligne par ligne

**`void main(List<String> arguments)`**  
Point d'entrée obligatoire de tout programme Dart. Sans cette fonction, le programme ne démarre pas. `void` signifie qu'elle ne retourne aucune valeur. `List<String> arguments` permet de récupérer les arguments passés en ligne de commande, même si on ne les utilise pas ici.

**`print('Hello world!')`**  
Affiche une chaîne de caractères dans le terminal. C'est l'équivalent du `console.log()` en JavaScript.

## Créer le projet depuis zéro

```bash
dart create --template=console-simple hello_forge
cd hello_forge
dart run bin/hello_forge.dart
```

`dart create` génère automatiquement la structure du projet : le dossier `bin/` contenant le point d'entrée, et le fichier `pubspec.yaml` qui définit le nom et la configuration du projet.
