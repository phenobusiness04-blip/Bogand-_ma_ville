BOGANDÉ – MA VILLE : projet Android (APK) depuis un téléphone

CONTENU ACTUEL
- Comptes e-mail/mot de passe et profils
- Publications texte, photos et vidéos
- Stories avec expiration prévue à 24 h
- Salon communautaire public
- Petites annonces
- Espace scolaire : cours, devoirs, annonces, quiz (publication de contenu)
- Entraide
- Liste des membres
- Interface mobile aux couleurs du Burkina Faso
- Workflow GitHub Actions pour construire un APK debug

IMPORTANT : ceci est une première version fonctionnelle de base, pas encore le réseau social complet annoncé.
La messagerie privée, amis, groupes, commentaires/réactions complets, notifications push,
notes scolaires privées, vérification des enseignants et véritable console de modération ne sont
pas encore développés. Les stories expirées sont masquées dans l'interface, mais pas supprimées
automatiquement. L'admin doit être attribué manuellement et sécurisé avant d'activer les outils admin.

INSTALLATION FIREBASE
1. Ouvrir le projet Firebase Bogande-Ma-Ville.
2. Authentication > Sign-in method > activer Email/Password.
3. Firestore Database > Rules : publier le contenu du fichier firestore.rules.
4. Storage > commencer / activer puis publier storage.rules.
5. Vérifier que le projet Firebase est bien celui configuré dans www/app.js.

CONSTRUIRE L'APK AVEC GITHUB (téléphone)
1. Créer un dépôt GitHub vide nommé Bogande-Ma-Ville.
2. Importer tous les fichiers et dossiers de ce ZIP en gardant leur structure.
3. Ouvrir Actions dans le dépôt, choisir "Construire APK Android", puis Run workflow.
   (Un push sur main lance aussi la compilation.)
4. Quand le travail est terminé, ouvrir le workflow vert, puis Artifacts,
   télécharger bogande-ma-ville-apk et extraire app-debug.apk.
5. Android peut demander d'autoriser l'installation depuis cette source.

SÉCURITÉ
- Ne jamais publier des règles Firestore ouvertes à tous.
- Ne jamais faire confiance à un rôle envoyé par l'inscription.
- Ne pas stocker de notes ou données sensibles de mineurs dans des collections publiques.
- La clé apiKey visible dans l'application est une configuration web Firebase, pas une clé admin.
- Pour une vraie mise en production, faire auditer les règles et ajouter validation serveur.
