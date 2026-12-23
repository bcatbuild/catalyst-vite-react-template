
<p align="center">
  <a href="https://react.dev">
    <img src="src/assets/react.svg" width="100" height="100" alt="React" align="middle" />
  </a>
  &nbsp;&nbsp;
  <img src="plus.svg" width="48" height="48" alt="+" align="middle" />
  &nbsp;&nbsp;
  <a href="https://bcat.website">
    <img src="https://www.bcat.website/assets/catalyst-logo-X1GLchXv.png" width="100" height="100" alt="Catalyst" align="middle" />
  </a>
</p>

<h1 align="center">Catalyst — Modèle React + Vite</h1>

<p align="center">
  Modèle de départ minimaliste pour <strong><a href="https://bcat.website">Catalyst</a></strong>, conçu avec <a href="https://react.dev">React</a>, TypeScript et <a href="https://vite.dev">Vite</a> pour lancer une application web vierge.
</p>

---

## Architecture et répartition des rôles

Contrairement à Expo sur mobile, React est une bibliothèque d'interface qui ne gère pas la compilation finale. Ce modèle combine quatre briques :

| Outil | Rôle dans le projet |
| :--- | :--- |
| **React** | Création de l'interface par composants et gestion de l'état |
| **TypeScript** | Typage statique et sécurité du code |
| **Vite** | Serveur de développement rapide (HMR) et bundling de production |
| **Catalyst** | Compilation dans le cloud, suivi des journaux et génération d'artefacts |

---

## Démarrage rapide

### Prérequis
- **Node.js** (version `20.19+` ou `22.12+` recommandée par Vite)
- **Yarn** et **Git**

### Installation et lancement

1. Cliquez sur **Use this template** > **Create a new repository** sur GitHub pour créer votre projet indépendant (ou clonez directement ce dépôt) :

   ```bash
   git clone https://github.com/bcatbuild/catalyst-template-vite-react.git
   cd catalyst-template-vite-react
   ```

2. Installez les dépendances et démarrez le serveur local :

   ```bash
   yarn install
   yarn dev
   ```

3. Ouvrez l'URL locale affichée dans le terminal (par défaut `http://localhost:5173`). Le rechargement à chaud (HMR) met à jour la page instantanément à chaque sauvegarde.

---

## Structure du projet

```text
├── public/             # Fichiers statiques servis tels quels à la racine
├── src/
│   ├── assets/         # Ressources importées dans le code (SVG, images)
│   ├── App.tsx         # Composant principal (à vider ou modifier pour démarrer)
│   ├── App.css         # Feuille de style du composant principal
│   ├── index.css       # Styles globaux
│   └── main.tsx        # Point d'entrée qui monte l'application React dans le DOM
├── index.html          # Page HTML racine (point d'entrée analysé par Vite)
├── package.json        # Dépendances et scripts du projet
├── tsconfig.json       # Configuration TypeScript
└── vite.config.ts      # Configuration du serveur et du build Vite
```

---

## Bases de React (Rappel rapide)

Dans React, une interface est découpée en composants (fonctions JavaScript retournant du JSX) et l'état local se gère avec le hook `useState` :

```tsx
import { useState } from 'react';

export default function Compteur() {
  const [total, setTotal] = useState(0);

  return (
    <button onClick={() => setTotal(total + 1)}>
      Clics : {total}
    </button>
  );
}
```

---

## Compilation et aperçu en local

Avant d'envoyer votre code en production, testez le build localement :

```bash
yarn build
yarn preview
```

- **`yarn build`** : vérifie le typage TypeScript (`tsc`) puis génère les fichiers optimisés dans le dossier `dist/`.
- **`yarn preview`** : lance un serveur local pour inspecter le rendu du dossier `dist/` avant déploiement.

---

## Déployer et compiler avec Catalyst

1. **Versionnez votre projet :** Poussez votre code sur GitHub ou GitLab en incluant impérativement le fichier `yarn.lock` (Catalyst accepte également une archive ZIP ou une URL).
2. **Importez sur Catalyst :** Connectez votre dépôt depuis votre espace [Catalyst](https://bcat.website).
3. **Configurez la cible :** Sélectionnez le framework et la cible **Web**.
4. **Suivez le build :** Consultez les journaux étape par étape en temps réel.
5. **Récupérez l'artefact :** Téléchargez le résultat du build et vérifiez son empreinte d'intégrité **SHA-256**.

---

## Variables d'environnement

- **Préfixe obligatoire :** Seules les variables commençant par `VITE_` (ex. `VITE_API_URL`) sont exposées au code client via `import.meta.env.VITE_API_URL`.
- **Sécurité :** Ces variables étant intégrées dans le code JavaScript public envoyé au navigateur, **ne stockez jamais de clés privées ou de secrets** dans un fichier `.env` côté client.

---

## Dépannage

| Symptôme | Cause probable et vérification |
| :--- | :--- |
| **`yarn build` échoue** | Corrigez les erreurs de typage signalées par TypeScript (`tsc`) dans le terminal. |
| **Écart entre local et cloud** | Vérifiez que `yarn.lock` est bien commité et que votre version de Node.js correspond. |
| **Page blanche après déploiement** | Contrôlez le chemin de base (`base`) dans `vite.config.ts` si l'app est hébergée dans un sous-dossier. |
| **Images manquantes** | Vérifiez que `src/assets/react.svg` et `plus.svg` sont présents à la racine/dossier indiqué. |

---

## Ressources

- **Plateforme Catalyst :** https://bcat.website
- **Documentation React :** https://react.dev/learn
- **Documentation Vite :** https://vite.dev/guide/
- **Modèle source :** https://github.com/codesandbox/codesandbox-template-vite-react

