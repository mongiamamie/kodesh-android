# קודש לה׳ · application Android

L'application web (`app/src/main/assets/index.html`) est embarquée dans une appli Android.
Elle fonctionne sans site ni hébergement.

## Mettre à jour l'appli

1. Remplacer `app/src/main/assets/index.html` par la nouvelle version.
2. Envoyer la modification sur la branche `main`.
3. GitHub fabrique tout seul l'appli (onglet **Actions**, environ 5 minutes).
4. Dans **Releases**, télécharger :
   - `kodesh-N.aab` : à déposer dans la console Google Play ;
   - `kodesh-N.apk` : à installer directement sur un téléphone pour tester.

Le numéro de version augmente tout seul à chaque fabrication.

## Clé de signature

La clé d'envoi (« upload key ») n'est pas dans le dépôt. GitHub la lit dans deux secrets
(Settings › Secrets and variables › Actions) :
- `KEYSTORE_BASE64` : le fichier `upload.jks`, encodé en base64 ;
- `KEYSTORE_PASSWORD` : son mot de passe.

Garder une copie du fichier `upload.jks` et du mot de passe en lieu sûr.
Avec la signature d'application Google Play, une clé d'envoi perdue peut être remplacée
en contactant le support Google Play.

- Nom du paquet : `com.kodeshlahashem.com`
- Empreinte SHA-256 de la clé d'envoi :
  `26:32:6D:00:DC:89:88:66:A4:FB:03:FE:FD:CD:3B:9F:4E:1B:DB:78:39:4E:25:62:14:74:5E:17:0E:B0:32:75`
