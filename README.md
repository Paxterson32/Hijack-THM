# Hijack-THM : contournement d'authentification par forge de cookies de session

Script Python écrit pour résoudre une étape du challenge **Hijack** de TryHackMe.

## Contexte

L'application cible construit son cookie de session de façon prévisible :

```
PHPSESSID = base64( nom_utilisateur + ":" + md5(mot_de_passe) )
```

Connaissant ce format, il suffit de générer le cookie pour chaque mot de passe d'une liste et de tester l'accès à la page d'administration. Le serveur ne voit jamais de tentative de connexion : la protection contre la force brute du formulaire est contournée.

## Fonctionnement

1. Lecture d'une liste de mots de passe (`password.txt`).
2. Pour chacun, calcul du cookie `base64(admin:md5(mot_de_passe))`.
3. Requête vers `/administration.php` avec ce cookie.
4. Le mot de passe est trouvé dès que la réponse ne contient plus « Access denied ».

## Utilisation

```bash
pip install requests
# Renseigner l'adresse de la machine TryHackMe dans BASE_IP
python3 script.py
```

## Ce que ce challenge montre

- Un identifiant de session doit être aléatoire et imprévisible, jamais dérivé des identifiants de l'utilisateur.
- MD5 ne convient pas pour protéger un mot de passe.
- La limitation des tentatives doit porter sur toute l'authentification, pas seulement sur le formulaire.

> Usage pédagogique uniquement, sur l'environnement d'entraînement TryHackMe.
