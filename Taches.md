# Fiches des tâches

Chaque tâche : une carte, une branche, une PR, un test fait par un pair.

## T01 · Arborescence des UO
Dossier : `scripts/ad`
- Écrire un script PowerShell rejouable qui crée l'arborescence des conventions.
- Protéger les UO contre la suppression accidentelle.

**Validé si :** deux exécutions de suite sans erreur.

## T02 · Comptes et groupes
Dossier : `scripts/ad` · Dépend de : T01
- Créer comptes et groupes à partir de `data/personnel.csv`.
- Traiter arrivées et départs : désactiver, retirer des groupes, déplacer.
- Mot de passe initial demandé à l'exécution, changement imposé.

**Validé si :** 11 comptes actifs, 2 désactivés.

## T03 · Partages et droits NTFS
Dossier : `scripts/partages` · Dépend de : T02
- Un partage par service selon AGDLP.
- Remplir la matrice des droits.

**Validé si :** un commercial n'ouvre pas le partage Comptabilite.

## T04 · Mots de passe et verrouillage
Dossier : `gpo`
- Définir la politique de mot de passe et de verrouillage et la justifier (ANSSI).
- Exporter la GPO et son rapport.

**Validé si :** compte verrouillé après le nombre d'essais défini.

## T05 · Durcissement des postes
Dossier : `gpo` · Dépend de : T01
- Verrouillage de session, pare-feu actif, restriction des administrateurs locaux, audit des ouvertures de session.
- Tester sur une UO pilote.

**Validé si :** `gpresult` montre les GPO sur PC01.

## T06 · Synchronisation Entra ID
Dossier : `entra` · Dépend de : T02
- Avec tenant : synchroniser une UO pilote.
- Sans tenant : procédure, choix de l'outil et risques.

**Validé si :** compte pilote visible, ou procédure validée par le chef.

## T07 · MFA et accès conditionnel
Dossier : `entra` · Dépend de : T06
- Exiger la MFA pour les administrateurs.
- Prévoir un compte d'accès d'urgence.
- Sans licence P1 : matrice des politiques et plan de test.

**Validé si :** cas autorisé et cas bloqué démontrés ou décrits.

## T08 · PKI interne
Dossier : `pki`
- Installer une autorité de certification AD CS.
- Signer la demande du serveur web pour intranet.meridiane.lab, puis révoquer un certificat de test.

**Validé si :** certificat approuvé sur PC01, certificat de test dans la CRL.

## T09 · Intranet en HTTPS (Docker)
Dossier : `docker` · Dépend de : T08
- Générer clé et demande de certificat avec SAN, faire signer par T08.
- Configurer nginx en TLS et rediriger 80 vers 443.

**Validé si :** navigateur de PC01 sans alerte ; clé absente du dépôt.

## T10 · DMZ (Docker)
Dossier : `docker`
- Séparer les réseaux dmz et interne.
- Retirer les publications de ports inutiles.

**Validé si :** depuis PC01, 5432 et 8080 fermés ; le proxy n'atteint pas la base.

## T11 · Filtrage
Dossier : `scripts/pare-feu`
- Remplir la matrice des flux avant d'écrire les règles.
- Filtrer l'hôte Debian (dont DOCKER-USER) et le pare-feu Windows.

**Validé si :** chaque flux autorisé passe, un flux interdit est bloqué.

## T12 · Journaux et incident
Dossier : `scripts/journaux`
- Analyser `data/journal-incident.csv` : chronologie, cause, impact.
- Écrire un script qui repère les rafales d'échecs.
- Proposer les corrections aux autres tâches.

**Validé si :** rapport d'incident d'une page et script testé.
