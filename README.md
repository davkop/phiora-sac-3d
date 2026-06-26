# Sac 3D — intégration Shopify (Liquid)

Modèle 3D du sac, prêt pour le web temps réel. Ce dépôt contient le fichier `sac.glb`
et un guide concret pour l'afficher dans un thème **Shopify** (Liquid), tournable 360° + AR.

## 📦 Télécharger le modèle

- **Fichier** : [`sac.glb`](./sac.glb) — clic droit → « Enregistrer le lien sous »
  (ou bouton **Code → Download ZIP** en haut du dépôt pour tout récupérer).
- **Aperçu local** : ouvre [`viewer.html`](./viewer.html) (visualiseur three.js autonome).

### Caractéristiques du fichier
| | |
|---|---|
| Format | glTF binaire (`.glb`) |
| Poids | **~264 Ko** (charge instantanée, même mobile) |
| Compression | **meshopt** (géométrie) + **WebP** (textures) |
| Échelle | réelle (~51 cm de haut), orienté Y-up |
| Décodeurs requis | aucun à installer : `<model-viewer>` ≥ 3.x les gère nativement |

---

## ✅ Méthode recommandée : `<model-viewer>` dans une section Liquid

`<model-viewer>` est le composant web standard (Google) pour la 3D/AR sur le web —
c'est aussi ce que Shopify utilise en interne. On garde le contrôle total du fond,
du cadrage et de l'éclairage.

### Étape 1 — Héberger le `.glb`

Choisir **une** des options (de la plus simple à la plus pro) :

| Option | URL à utiliser | Quand |
|---|---|---|
| **A. Shopify Files** *(recommandé prod)* | Admin → Paramètres → **Fichiers** → téléverser `sac.glb` → copier l'URL `https://cdn.shopify.com/s/files/.../sac.glb` | Production. CDN Shopify, rapide, CORS OK. |
| **B. jsDelivr** *(CDN gratuit depuis ce dépôt)* | `https://cdn.jsdelivr.net/gh/davkop/phiora-sac-3d@main/sac.glb` | Test ou prod légère. CDN mondial, CORS OK. |
| **C. GitHub raw** | `https://raw.githubusercontent.com/davkop/phiora-sac-3d/main/sac.glb` | Test rapide. |

> ⚠️ Ne pas servir le `.glb` depuis un fichier local : ça déclenche une erreur CORS.
> Toujours une URL https (Shopify Files / jsDelivr).

### Étape 2 — Charger le script `model-viewer` (une seule fois)

Dans `layout/theme.liquid`, juste avant `</head>` :

```html
<script type="module" src="https://ajax.googleapis.com/ajax/libs/model-viewer/3.5.0/model-viewer.min.js"></script>
```

### Étape 3 — Ajouter la section

Le fichier prêt à coller est ici : [`sections/sac-3d.liquid`](./sections/sac-3d.liquid).
Copier son contenu dans un nouveau fichier `sections/sac-3d.liquid` du thème
(Admin → Thèmes → **Modifier le code** → *Sections* → **Ajouter une section**).

### Étape 4 — Placer la section dans la page

- **Via l'éditeur de thème** : Personnaliser → **Ajouter une section** → « Sac 3D »
  (sur la page produit, la page d'accueil ou une page dédiée). Coller l'URL du `.glb`
  dans les réglages de la section.
- **Via un template** : ajouter `{% section 'sac-3d' %}` où voulu.

---

## ⚙️ Réglages clés (déjà dans la section)

| Attribut model-viewer | Effet |
|---|---|
| `exposure="0.85"` + `tone-mapping="neutral"` | rendu **satiné fidèle** (pas surexposé) |
| `camera-orbit="-38deg 74deg auto"` | vue **3/4** qui montre les fermetures (cadenas, zips) |
| `shadow-intensity="1"` | ombre douce au sol |
| fond `#e8e8ec` (réglable) | fond gris clair → le sac noir **ressort** |
| `ar ar-modes="webxr scene-viewer quick-look"` | **bouton AR** sur mobile (iOS Quick Look / Android) |
| `camera-controls` | glisser pour tourner, pincer pour zoomer |

Tous ces réglages sont éditables dans le schema de la section (fond, hauteur,
rotation auto) ou directement dans le code.

---

## 🚀 Performance

- `loading="lazy"` : le modèle ne se charge que quand il entre à l'écran.
- Pour ne charger qu'au clic : ajouter `reveal="interaction"` + un `poster="…jpg"`.
- 264 Ko → impact négligeable sur les Core Web Vitals.

---

## 🪶 Méthode alternative : upload 3D natif Shopify

Admin → **Produit** → *Media* → **Ajouter un modèle 3D** → téléverser `sac.glb`.
Shopify l'affiche automatiquement (model-viewer + AR). Plus simple, mais on perd
le contrôle du fond / cadrage / éclairage custom.

> Si Shopify refuse le `.glb` compressé à l'upload, demander une version non
> compressée (sans meshopt) — c'est fourni en 2 min.

---

## 🛠️ Dépannage

| Symptôme | Cause / solution |
|---|---|
| Rien ne s'affiche | Console (F12). Erreur **CORS** → héberger sur Shopify Files ou jsDelivr (pas en local). |
| Modèle trop sombre / clair | ajuster `exposure` (0.7 → 1.1). |
| Mauvais angle au chargement | ajuster `camera-orbit` (azimut, élévation, distance). |
| Pas d'AR sur iPhone | normal en desktop ; l'AR n'apparaît que sur mobile (iOS/Android). |
| Modèle ne charge pas | vérifier que model-viewer est en **≥ 3.x** (meshopt/WebP). |

---

*Fichier généré pour l'intégration Shopify du sac 3D. Questions / version non-compressée
/ autre angle : repasser la demande.*
