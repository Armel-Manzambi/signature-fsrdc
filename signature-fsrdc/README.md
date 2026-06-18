# Générateur de signature email FSRDC

Outil interne permettant aux agents du **Fonds Social de la République Démocratique du Congo (FSRDC)** de générer leur signature email officielle.

🔗 **Production** : [portail.fondsocialrdc.org/signature/](https://portail.fondsocialrdc.org/signature/)

## Aperçu

Application web mono-page qui permet à chaque agent FSRDC de :

- Saisir ses informations personnelles (nom, poste, téléphone, email, adresse)
- Choisir un thème de couleur parmi 5 variations sombres élégantes
- Prévisualiser sa signature en temps réel
- Copier le rendu visuel prêt à coller dans Gmail, Outlook ou tout client mail
- Ou récupérer le code HTML brut pour intégration développeur

Les éléments institutionnels (site web, réseaux sociaux, disclaimer de confidentialité) sont **verrouillés** afin de garantir la cohérence de l'image de l'institution.

## Fonctionnalités

- ✅ **Logo officiel** des armoiries de la RDC embarqué en base64 (aucune dépendance externe)
- ✅ **5 thèmes de couleur** : Marine profonde, Bleu institutionnel, Forêt, Ardoise, Bordeaux sombre
- ✅ **Disclaimer de confidentialité** en français, conforme aux bonnes pratiques
- ✅ **Réseaux sociaux verrouillés** : Facebook, LinkedIn, TikTok, X / Twitter
- ✅ **Bande tricolore RDC** (bleu / jaune / rouge) en séparateur visuel
- ✅ **Copie intelligente** : rendu visuel formaté ou code HTML brut
- ✅ **Responsive** : interface qui s'adapte aux écrans mobiles
- ✅ **Aucune dépendance** : HTML / CSS / JavaScript vanilla, fichier unique

## Stack technique

- **HTML / CSS / JavaScript** statique mono-fichier
- **Cloudflare Workers Assets** pour l'hébergement
- **Wrangler** pour le déploiement

## Structure du projet

```
fsrdc-signature/
├── index.html         # Application complète (page + logique + logo embarqué)
├── logo-fsrdc.png     # Logo officiel source (pour référence)
├── wrangler.jsonc     # Configuration Cloudflare
└── README.md          # Cette documentation
```

> Note : `index.html` est totalement autonome. Le logo des armoiries RDC est embarqué en base64 dans le code et utilisé dans chaque signature générée.

## Intégration

L'application est actuellement déployée comme sous-section du portail principal FSRDC à l'adresse `/signature/`.

Elle peut également être déployée de façon autonome (voir section *Déploiement*).

## Déploiement

### Prérequis

- Node.js installé
- Compte Cloudflare configuré (`npx wrangler login` la première fois)

### En tant que sous-section du portail (recommandé)

Le fichier `index.html` est copié dans le dossier `signature/` du projet `portail-fsrdc`, puis déployé via :

```bash
cd portail-fsrdc
npx wrangler deploy
```

### En tant qu'application autonome

```bash
cd fsrdc-signature
npx wrangler deploy
```

L'URL produite sera `https://fsrdc-signature.<votre-compte>.workers.dev/`.

### Développement local

```bash
npx wrangler dev
```

L'application est accessible sur `http://localhost:8787`.

## Utilisation

1. Ouvrir l'application dans un navigateur
2. Remplir les champs personnels (nom, poste, téléphone, email, adresse)
3. Choisir un thème de couleur
4. Cliquer sur **« Copier la signature »**
5. Coller (Ctrl+V) dans la zone signature de Gmail / Outlook

### Compatibilité clients mail

- ✅ Gmail (Web + mobile)
- ✅ Outlook Desktop (Windows / Mac)
- ✅ Outlook Web
- ✅ Apple Mail
- ✅ Thunderbird

## Identité visuelle

- **Couleurs RDC** : bleu (#2E86AB), jaune (#F4C542), rouge (#C8001A)
- **Couleur institutionnelle FSRDC** : marine #0A1F3D, bleu #1A4B8A
- **Logo** : armoiries de la République Démocratique du Congo

## Liens institutionnels (verrouillés)

- **Site web** : [www.fondsocial.cd](https://www.fondsocial.cd)
- **Facebook** : [Fonds Social RDC](https://www.facebook.com/share/17Kt91XoXW/?mibextid=wwXIfr)
- **LinkedIn** : [fonds-social-de-la-rdc](https://www.linkedin.com/company/fonds-social-de-la-rdc/)
- **TikTok** : [@fondssocialrdc](https://www.tiktok.com/@fondssocialrdc)
- **X / Twitter** : [@fsrdc50050](https://x.com/fsrdc50050)

## Licence

Usage interne FSRDC — Tous droits réservés.

## Maintenance

**Responsable** : Armel Manzambi — Chargé du Numérique, Direction des Systèmes d'Information

📧 [armel.manzambi@fondsocial.cd](mailto:armel.manzambi@fondsocial.cd)
