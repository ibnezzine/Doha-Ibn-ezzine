# 🐍 README – Mon premier programme Python

## 1. Présentation du projet

Ce projet consiste à réaliser un premier programme en Python permettant d'interagir avec l'utilisateur à travers des messages et des saisies au clavier.

## 2. Code source

```python
print("Bonjour Python")
print("Ceci est mon premier programme Python")

prenom = input("Quel est votre prénom ? ")
print(f"Bonjour {prenom}, Ravi de te rencontrer !")
print(f"Ton prénom contient {len(prenom)} caractères.")

age = int(input("Quel est ton âge ? "))
print(f"Dans 5 ans, tu auras {age + 5} ans.")

print("Merci, fin du programme !")
```

## 3. Fonctionnement du programme

Le programme réalise les opérations suivantes :

1. Affiche un message de bienvenue.
2. Demande à l'utilisateur de saisir son prénom.
3. Affiche un message personnalisé.
4. Calcule et affiche le nombre de caractères du prénom.
5. Demande à l'utilisateur de saisir son âge.
6. Calcule son âge dans 5 ans.
7. Affiche un message de fin.

## 4. Notions Python utilisées

| Instruction | Rôle |
|---|---|
| `print()` | Afficher un message |
| `input()` | Saisir une information |
| `len()` | Compter les caractères |
| `int()` | Convertir en entier |
| `f-string` | Insérer une variable dans un texte |

## 5. Exemple d'exécution

```text
Bonjour Python
Ceci est mon premier programme Python
Quel est votre prénom ? Sara
Bonjour Sara, Ravi de te rencontrer !
Ton prénom contient 4 caractères.
Quel est ton âge ? 18
Dans 5 ans, tu auras 23 ans.
Merci, fin du programme !
```

## 6. Exécution du programme

Pour exécuter ce programme :

1. Enregistrer le code dans un fichier nommé `main.py`.
2. Ouvrir un terminal.
3. Exécuter la commande :

```bash
python main.py
```

## 7. Conclusion

Ce premier programme m'a permis de découvrir les bases du langage Python, notamment l'affichage, la saisie des données, les variables, la conversion des types et les opérations arithmétiques.

**Merci pour votre attention !**
