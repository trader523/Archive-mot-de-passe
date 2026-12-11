# Coffre-fort de mots de passe — by SR

Programme Windows pour ranger ses identifiants et mots de passe, protégé par un code.

## ⬇ Télécharger

**[Coffre-Mots-De-Passe.exe](https://github.com/trader523/Archive-mot-de-passe/raw/main/apps/Coffre-Mots-De-Passe.exe)** (dossier [`apps`](apps)) — version 3.0.0

Aucune installation : place le fichier dans un dossier à toi et double-clique dessus.

## 🔑 Premier lancement

- Code d'ouverture : **1234**
- Change-le tout de suite : **⚙ Paramètres → Changer le mot de passe**.
- Tes mots de passe restent sur ton PC (fichier `coffre_donnees.dat` créé à côté du programme) : rien n'est envoyé sur internet.

Si Windows affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires → Exécuter quand même** (le programme n'est pas signé par une société).

## 🔒 Sécurité

- Données chiffrées en **AES-256-GCM** ; la clé est tirée de ton code par **scrypt** (lent exprès : deviner un code prend très longtemps).
- Toute modification du fichier est détectée ; un fichier abîmé n'est jamais écrasé (il est mis de côté).
- Copie de secours automatique avant chaque enregistrement (`coffre_donnees.dat.bak`).
- Choisis un code long : la protection dépend surtout de lui.

## Fonctions

- Catégories, recherche, générateur de mots de passe, copie avec effacement automatique du presse-papiers
- Bouton « ↶ Annuler » juste après une suppression (ou Ctrl+Z)
- 6 langues : français, English, Español, Deutsch, Italiano, Português (⚙ Paramètres)
- Mises à jour proposées automatiquement, vérifiées par signature numérique
- Programme écrit en C# (.NET Framework 4.8, déjà inclus dans Windows) : léger et rapide

Toutes les versions : [Releases](https://github.com/trader523/Archive-mot-de-passe/releases)
