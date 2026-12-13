# TALK PRO — Prototype v1.0

## Fonctionnalités incluses
- Traduction écrite français ↔ anglais via l'API MyMemory.
- Reconnaissance vocale du navigateur (Chrome/Edge recommandé).
- Lecture des traductions par synthèse vocale du navigateur.
- Mode conversation bidirectionnel, avec déclenchement manuel de chaque prise de parole.
- Module d'apprentissage : 8 mini-leçons professionnelles, écoute et répétition.
- Historique local sur l'appareil.
- PWA installable sur Android et ordinateur, avec cache de l'interface.

## Démarrage rapide (web)
1. Décompresser le ZIP.
2. Ouvrir un terminal dans le dossier `talk_pro`.
3. Installer Node.js si nécessaire.
4. Exécuter `npm install`.
5. Exécuter `npx serve www` puis ouvrir l'adresse locale indiquée.

Pour le microphone et l'installation PWA, déployer sur un hébergement HTTPS (ou utiliser localhost pendant le développement). L'ouverture directe du fichier index.html peut bloquer certaines fonctions.

## Créer le projet Android
Prérequis : Node.js, Android Studio et Android SDK.
Depuis le dossier du projet :
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Dans Android Studio, tester sur un appareil/émulateur puis générer un APK via Build > Build Bundle(s) / APK(s) > Build APK(s).
Le prototype est une PWA responsive utilisable sur Android et peut être emballé en application Android via Capacitor.

## Limites et points à sécuriser avant production
- La traduction utilise MyMemory via une requête Internet publique. Les quotas, la disponibilité et les conditions du service peuvent évoluer. Ne pas y envoyer de données confidentielles ou de contrats non anonymisés.
- La reconnaissance vocale dépend du navigateur/appareil et peut transmettre l'audio au fournisseur du navigateur. Le support varie selon les navigateurs.
- La synthèse vocale utilise les voix installées sur l'appareil.
- Le mode conversation est semi-automatique : l'utilisateur appuie pour chaque tour. Une vraie conversation mains libres nécessite une architecture audio temps réel et un service STT/traduction/TTS dédié.
- Le suivi de prononciation est une première version basée sur le texte reconnu, pas une notation phonétique.
- Avant commercialisation : choisir un fournisseur de traduction/STT/TTS avec contrat, quotas, politique de confidentialité et clés API protégées côté serveur; ajouter authentification, sauvegarde sécurisée, tests et conformité juridique.
