# Ti Gîtes Nature

Site vitrine des trois gîtes **Ti Bambou**, **Ti Family** et **Ti Lodge**, à Sainte-Anne (Guadeloupe).

Site statique — pas de base de données, pas de WordPress. Un simple `index.html` et ses images.

## Contenu

```
index.html              la page complète (HTML + CSS + JS intégrés)
assets/img/hero.webp    la villa, la piscine et le jacuzzi
assets/img/ti-*.webp    une photo par gîte
assets/img/logo-*.png   emblème et favicon
```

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

Tout est dans `index.html` : le CSS est dans le `<style>` en haut, le JS dans le `<script>` en bas.
Les textes se modifient directement dans le HTML.

Pour remplacer une photo, écraser le fichier correspondant dans `assets/img/` en gardant le même nom.
Format WebP recommandé — 2000 px de large pour le hero, 900 px pour les cartes.

## À savoir

- Le formulaire de contact bascule en `mailto:` tant qu'aucun endpoint d'envoi n'est branché.
- Le compteur de visites (panneau admin, accessible via `#admin` ou en tapant `admin` au clavier)
  est encore en `localStorage` : il compte **par appareil**, pas globalement.
