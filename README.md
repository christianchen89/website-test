# Site vitrine — Établissements Dos Santos Joao

Site vitrine de l'entreprise de maçonnerie **Établissements Dos Santos Joao** (Barbery, Oise).
HTML/CSS statique, sans framework ni dépendance — hébergeable partout, y compris sur GitHub Pages.

## Design

Direction « premium sombre » : plaque de laiton gravée sur pierre de taille.

- Palette : noir chaud `#16130F`, ivoire `#EDE6D8`, accent bronze `#C2A15C`
- Typographies (Google Fonts) : Marcellus (titres lapidaires), Public Sans (texte), IBM Plex Mono (étiquettes)
- Numérotation du processus en chiffres romains, filets hairline, grilles « en assises »
- Responsive (menu mobile ≤ 720 px), `prefers-reduced-motion` respecté

Tout le thème est piloté par les variables CSS en tête de `style.css` — changer la teinte
du bronze ou du fond se fait en une ligne.

## Structure

| Fichier | Rôle |
|---|---|
| `index.html` | Accueil : hero, chiffres, services, processus, avis, zone d'intervention, FAQ |
| `services.html` | Détail des 5 métiers |
| `realisations.html` | Portfolio filtrable + avis clients |
| `a-propos.html` | Histoire familiale (2003 → aujourd'hui), équipe, données légales |
| `devis.html` | Formulaire de demande de devis |
| `contact.html` | Coordonnées, horaires, carte Google Maps |
| `mentions-legales.html` | Mentions légales et RGPD |
| `404.html` | Page d'erreur (prise en charge automatique par GitHub Pages) |
| `style.css` | Feuille de style unique |
| `favicon.svg` | Icône du site |
| `sitemap.xml`, `robots.txt` | Référencement |

SEO intégré : données structurées Schema.org (`GeneralContractor`) sur l'accueil,
balises Open Graph sur toutes les pages, méta descriptions localisées.

## Mise en ligne sur GitHub Pages

1. Pousser ce dépôt sur GitHub (voir plus bas).
2. Sur GitHub : **Settings → Pages → Source : Deploy from a branch → Branch : `main` / `(root)`**.
3. Le site est servi sur `https://VOTRE-COMPTE.github.io/NOM-DU-DEPOT/`.
4. Pour un domaine personnalisé : renseigner le champ *Custom domain* et créer
   les enregistrements DNS chez le registrar.

## À faire avant la mise en production

- [ ] **Formulaire de devis** : il affiche une confirmation mais n'envoie rien.
      Brancher [Formspree](https://formspree.io) (remplacer `action="#"` par l'URL
      fournie et retirer l'attribut `onsubmit` dans `devis.html`).
- [ ] **Domaine** : remplacer `VOTRE-DOMAINE.fr` dans `sitemap.xml` et `robots.txt`
      par l'URL réelle (domaine perso ou `*.github.io`).
- [ ] **Hébergeur** : compléter la section « Hébergement » de `mentions-legales.html`
      (pour GitHub Pages : GitHub, Inc., 88 Colin P. Kelly Jr. St, San Francisco, CA 94107, USA).
- [ ] **Photos** : remplacer les textures des réalisations par de vraies photos de
      chantiers — dans `realisations.html`, remplacer `<div class="fond f-XXXX"></div>`
      par `<img class="fond" src="photos/nom.jpg" alt="…" style="object-fit:cover">`.

## Après la mise en ligne

- Ajouter l'URL du site sur la fiche Google Business Profile (note actuelle : 5,0/5).
- Déclarer `sitemap.xml` dans Google Search Console.
- Ajouter le lien du site sur la page Facebook de l'entreprise.

## Développement local

Aucun outillage requis : ouvrir `index.html` dans un navigateur, ou lancer
`python3 -m http.server` dans le dossier pour un serveur local.
