# Ti Gîtes Nature

Site vitrine des trois gîtes **Ti Bambou**, **Ti Family** et **Ti Lodge**, à Sainte-Anne (Guadeloupe).

Site statique — pas de base de données, pas de WordPress. Des pages HTML et leurs images.

## Contenu

```
index.html                  l'accueil (HTML + CSS + JS intégrés)
ti-bambou.html              fiche + galerie photos — GÉNÉRÉE, ne pas éditer à la main
ti-family.html              idem
ti-lodge.html               idem
404.html                    page d'erreur, même habillage que le site — GÉNÉRÉE
sitemap.xml                 les 4 URL pour Google — GÉNÉRÉ
robots.txt                  autorise tout + pointe le sitemap — GÉNÉRÉ
.htaccess                   adresse canonique + anciennes URL WordPress — GÉNÉRÉ
assets/img/villa.webp       la grande photo de l'accueil (allée et villa)
assets/img/partage.jpg      l'aperçu des liens partagés (1200×630)
assets/img/ti-*.webp        la photo de couverture de chaque gîte
assets/img/gites/*.webp     les galeries (grande version + vignette `-t`)
assets/img/logo-*.png       emblème et favicon
```

Les trois fiches sont **générées** par `../build_pages.py` à partir de `index.html`
(CSS, nav, pied de page et scripts sont repris tels quels) et des données du script.
Pour les régénérer :

```
python build_photos.py    # (re)fabrique les images depuis photos-wordpress/
python build_pages.py     # 3 fiches + tigites.html + 404.html + sitemap/robots/.htaccess
```

Le domaine utilisé pour les URL canoniques et le sitemap est la constante `BASE` en haut de
`build_pages.py` — c'est le seul endroit à changer s'il évolue.

## Déploiement

Le site est déployé sur Hostinger via l'outil Git de hPanel. **Un `git push` sur `main` met le site à jour.**

Configuration côté hPanel (à faire une seule fois) :

1. hPanel → *Sites web* → **tigitesnature.fr** → *Avancé* → **Git**
2. Dépôt : `https://github.com/nprieto-ext/Ti-Gites-Nature.git` — branche `main` — répertoire : `public_html`
3. Créer le déploiement, puis copier l'**URL de webhook** proposée
4. La coller dans GitHub → *Settings* → *Webhooks* → *Add webhook* (content type `application/json`)

Sans le webhook, le déploiement fonctionne quand même : il suffit de cliquer sur **Deploy** dans hPanel après chaque push.

> ⚠️ `public_html` doit être vidé de l'installation WordPress avant le premier déploiement.

## Modifier le site

L'accueil est dans `index.html` : le CSS est dans le `<style>` en haut, le JS dans le `<script>` en bas.
Les textes se modifient directement dans le HTML.

Les fiches des gîtes se modifient dans **`../build_pages.py`** (textes, tarifs, équipements) et
dans **`../build_photos.py`** (choix et légendes des photos), puis on relance les deux scripts.
Une modification du CSS ou de la nav dans `index.html` se propage aux fiches au prochain build.

Pour remplacer une photo d'accueil, écraser le fichier correspondant dans `assets/img/` en gardant
le même nom. Format WebP recommandé — 2000 px de large pour le hero, 900 px pour les cartes.

## Référencement Google

Le site remplace une installation WordPress dont Google garde les anciennes adresses en mémoire.
Le `.htaccess` s'en occupe, et il est **généré** par `build_pages.py` (liste `OLD_URLS`) :

| ancienne adresse         | redirection 301 vers |
| ------------------------ | -------------------- |
| `/tifamily/`             | `/ti-family.html`    |
| `/tilodge/`              | `/ti-lodge.html`     |
| `/logementtibambou/`     | `/ti-bambou.html`    |
| `/rooms/`                | `/#gites`            |
| `/ti-gites-natures/`     | `/`                  |
| `/wp-sitemap.xml`        | `/sitemap.xml`       |

Il force aussi **une seule adresse canonique** — `https://tigitesnature.fr`, sans `www` — et renvoie
`/index.html` sur `/`. C'est ce qui fait disparaître le motif *« Autre page avec balise canonique
correcte »* de la Search Console : ce n'est pas une erreur (le `<link rel="canonical">` faisait déjà
son travail), mais avec les 301 Google n'a plus de doublon à signaler.

Le reste des vieilles adresses WordPress (`/wp-content/…`, `/feed/`, `/wp-login.php`…) **doit rester
en 404** : c'est le signal correct pour que Google les retire de son index. Les rediriger vers
l'accueil serait un « soft 404 », que Google pénalise. Elles arrivent donc sur `404.html`.

Après un déploiement, dans la [Search Console](https://search.google.com/search-console) :
*Indexation › Pages* → cliquer chaque motif → **Valider la correction**. Le contrôle prend
quelques jours à deux semaines.

## Statistiques de visite

Panneau admin caché : ajouter `#admin` à l'URL, ou taper `admin` au clavier sur la page.

Il affiche les vues et les clics (Booking, WhatsApp, email). Deux sources :

- **local** — `localStorage`, compte ce que fait *cet appareil*. Toujours disponible, y compris
  hors ligne. C'est le repli si GoatCounter ne répond pas.
- **global** — [Umami](https://umami.is), le total de *tous* les visiteurs, avec un vrai tableau
  de bord (pages vues, provenance, pays, appareils). Sans cookie ni donnée personnelle :
  aucun bandeau de consentement n'est nécessaire. Offre *Hobby* gratuite : 100 k événements/mois,
  3 sites, 6 mois d'historique.

À faire une seule fois pour activer le global :

1. Créer un compte sur [cloud.umami.is](https://cloud.umami.is) et y ajouter le site
   `tigitesnature.fr`.
2. Copier le **Website ID** (un UUID, dans *Settings › Websites*) dans la constante `UM_ID`
   du `<script>` de `index.html`. Tant qu'elle est vide, rien n'est envoyé.
3. Toujours dans *Settings › Websites*, activer le **Share URL** et copier le slug de fin
   d'adresse dans `UM_SHARE` : il permet d'ouvrir le tableau de bord depuis le panneau admin,
   sans mot de passe.
4. Relancer `python build_pages.py`, puis pousser.

Config en place : site **TiGites**, `UM_ID` = `3f5a8896-…f23001`,
tableau de bord partagé = <https://cloud.umami.is/share/v9bF7R1ERaE7gImO>.

Les clics sont envoyés comme événements : `clic-booking`, `clic-whatsapp`, `clic-email`,
`demande-formulaire`. Le comptage est désactivé automatiquement en local (`file://`, `localhost`).
Le bouton *Réinitialiser* du panneau ne remet à zéro que les compteurs de l'appareil.

> **Pourquoi le panneau n'affiche pas le total global.** Umami Cloud n'expose pas de compteur
> public : testé le 06/08/2026, `cloud.umami.is/api/share/<slug>` répond 404 et
> `api.umami.is/v1/share/<slug>` répond 400. Les endpoints de statistiques exigent une clé d'API,
> et **ce dépôt est public** — une clé y serait lisible par tout le monde. Le panneau affiche donc
> les chiffres de l'appareil et renvoie vers le tableau de bord partagé, qui lui a le vrai total.
> Pour ramener les chiffres dans le panneau il faudrait un petit relais côté serveur
> (Cloudflare Worker ou équivalent) qui garde la clé et n'expose que les totaux.

## À savoir

- Le formulaire de contact bascule en `mailto:` tant qu'aucun endpoint d'envoi n'est branché.
