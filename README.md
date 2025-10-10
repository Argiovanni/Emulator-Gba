# Emulator-Bank

Une bibliothèque d'émulateur écrit pour Linux.  
Ce projet a un but éducatif et expérimental : comprendre le fonctionnement interne de différent hardware et apprendre à concevoir un émulateur bas niveau. 

---

## 🚀 Compilation & exécution

### Prérequis

TODO:


### Compilation et Exécution

Pour compiler l'émulateur X dont le code est dans le dossier X_src : 
- créer un dossier `build_X` et se placer dedans
- faire `$ cmake .. `
- puis `$ make`
- binare exéccutable est nommé `X`

ex avec Chip8 (dont le code est dans Chip8_src) : 
```bash
mkdir build_Chip8
cd build_Chip8
cmake ..
make
```

Pour l'exécution : [actuellement seulement l'émulateur Chip8 est fonctionel]
#### Chip8
```bash
cd build_Chip8
./Chip8 <Scale> <Delay> <Path_to_ROM_file>
```

---

## ⚖️ Avertissement légal

Ce projet **ne contient aucune ROM** et n’en fournira jamais.
Pour utiliser cet émulateur, vous devez posséder **vos propres copies légales** des jeux GBA que vous émulez.
L’auteur n’encourage ni ne cautionne le piratage sous quelque forme que ce soit.

---

## 📜 Licence

Ce projet est sous licence **MIT**.
Vous êtes libre d’utiliser, copier, modifier et distribuer ce code, à condition de conserver le copyright et la licence.

Voir le fichier [LICENSE](./LICENSE) pour plus de détails.

---

## ✨ Contributions

Les contributions (issues, pull requests, améliorations) sont les bienvenues !
N’hésitez pas à proposer des correctifs, nouvelles fonctionnalités ou optimisations.

---
