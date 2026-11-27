# Lattice Crypto Lab — SecureVault

Projet de cryptographie appliquée : LWE/Mini-Kyber (construction) + attaque ECDSA par nonce
faible (cryptanalyse). Contexte complet, mathématiques et roadmap détaillée dans
`../Lattice_Crypto_Lab_Project.pdf`.

## Installation

Environnement Kali/Debian protégé (PEP 668) -> on utilise un environnement virtuel dédié,
déjà créé dans ce dossier (`.venv/`). Pour (re)créer ou mettre à jour :

```bash
cd Lattice_LWE-Mini-Kyber
python3 -m venv .venv
source .venv/bin/activate
pip install numpy matplotlib jupyter nbconvert ecdsa sympy
# Pour l'export PDF des notebooks (une seule fois) :
pip install nbconvert[webpdf] playwright
playwright install chromium
```

Pour le module LLL (Phase 5), SageMath tourne via Docker (déjà testé) :

```bash
docker pull sagemath/sagemath:latest
```

## Comment lancer

**Activer l'environnement** (à faire à chaque nouvelle session de terminal) :

```bash
cd Lattice_LWE-Mini-Kyber
source .venv/bin/activate
```

**Ouvrir un notebook en interactif** (Jupyter dans le navigateur) :

```bash
jupyter notebook 00_fondations/00_fondations.ipynb
# ou, pour parcourir tout le dossier :
jupyter notebook .
```

**Exécuter un notebook en entier depuis le terminal** (sans l'ouvrir) :

```bash
jupyter nbconvert --to notebook --execute --inplace 00_fondations/00_fondations.ipynb
```

**Exporter un notebook en HTML ou PDF** (après l'avoir exécuté) :

```bash
jupyter nbconvert --to html --template classic 00_fondations/00_fondations.ipynb
jupyter nbconvert --to webpdf --allow-chromium-download 00_fondations/00_fondations.ipynb
```

**Lancer une attaque LLL via SageMath/Docker** (Phase 5, exemple) :

```bash
docker run --rm -v /tmp:/tmp sagemath/sagemath:latest sage /tmp/mon_script.sage
```

## Structure

```text
Lattice_LWE-Mini-Kyber/
├── .venv/                  environnement virtuel Python (non versionné)
├── 00_fondations/          Phase 1 -- rappels (voir "Avancement" ci-dessous)
│   ├── 00_fondations.ipynb
│   ├── 00_fondations.html
│   └── 00_fondations.pdf
├── 01_lwe/                 Phase 2-3 -- Mini-LWE, keygen/encrypt/decrypt, bruit
│   ├── 01_mini_lwe.ipynb
│   ├── 01_mini_lwe.html
│   ├── 01_mini_lwe.pdf
│   ├── 02_noise_experiment.ipynb
│   ├── 02_noise_experiment.html
│   └── 02_noise_experiment.pdf
├── 02_ecdsa/                Phase 4 -- ECDSA de base (keygen/sign/verify)
│   ├── 02_ecdsa_basics.ipynb
│   ├── 02_ecdsa_basics.html
│   └── 02_ecdsa_basics.pdf
├── 03_ecdsa_nonce_reuse/    Phase 4 -- Hypothèse A (algèbre pure)
│   ├── 03_nonce_reuse_attack.ipynb
│   ├── 03_nonce_reuse_attack.html
│   └── 03_nonce_reuse_attack.pdf
├── 04_ecdsa_hnp_lll/        Phase 5 -- Hypothèse B (HNP + LLL, objectif avancé)
│   ├── 04_hnp_lll_attack.ipynb
│   ├── 04_hnp_lll_attack.html
│   └── 04_hnp_lll_attack.pdf
├── notebooks/               Phase 6 -- démonstration complète (intégration finale)
│   ├── demo_complete.ipynb
│   ├── demo_complete.html
│   └── demo_complete.pdf
├── results/                 graphiques et sorties d'expériences
└── notes/                   notes techniques internes (technical_notes.md -- plan de présentation)
```

## Avancement -- **projet complet** (socle garanti = Phases 1-4, objectif avancé = Phase 5)

| Phase | Contenu | Statut | Livrable |
|---|---|---|---|
| 1 | Fondations (arithmétique modulaire, vecteurs/matrices, lattice, LLL) | ✅ Fait | `00_fondations/00_fondations.{ipynb,html,pdf}` |
| 2 | Mini-LWE : keygen, encrypt, decrypt | ✅ Fait | `01_lwe/01_mini_lwe.{ipynb,html,pdf}` |
| 3 | Expérience de bruit (taux de succès vs amplitude) | ✅ Fait | `01_lwe/02_noise_experiment.{ipynb,html,pdf}` |
| 4 | ECDSA + nonce réutilisé (Hypothèse A) | ✅ Fait | `02_ecdsa/02_ecdsa_basics.*`, `03_ecdsa_nonce_reuse/03_nonce_reuse_attack.*` |
| 5 | HNP + LLL (Hypothèse B, objectif avancé) | ✅ Fait | `04_ecdsa_hnp_lll/04_hnp_lll_attack.{ipynb,html,pdf}` |
| 6 | Finalisation (intégration, démo, présentation) | ✅ Fait | `notebooks/demo_complete.{ipynb,html,pdf}`, `notes/technical_notes.md` |

### Ce qui a été fait (Phase 1)

- Rappel d'arithmétique modulaire (addition, multiplication, inverse via `pow(a,-1,q)`),
  vérifié sur deux exemples numériques.
- Rappel vecteurs/matrices (`numpy`), `B @ z` comme opération centrale du projet, norme
  euclidienne -- reprend l'exemple exact du TP1 (`B=[[4,1],[1,3]]`, `z=(2,-1)` → `(7,-1)`).
- Visualisation de la lattice $\Lambda(B)$ (grille régulière, confirmée).
- Rappel LLL : résultat du TP1 (`[[105,821],[13,102]] → [[1,5],[-7,2]]`), vérifié par le
  déterminant (37 des deux côtés = même lattice).
- Environnement virtuel Python mis en place (`numpy`, `matplotlib`, `jupyter`, `ecdsa`,
  `sympy`), export HTML et PDF fonctionnels.

Rien de nouveau n'a été inventé en Phase 1 -- tout reprend des résultats déjà vérifiés
ensemble en TP1 et dans le cours (Chapitre 1).

### Ce qui a été fait (Phase 2)

- `KeyGen` : `A` (5×3), `s` secret, `e` petit bruit, `b = A@s+e mod q` -- mêmes paramètres
  (`q=17, n=3, m=5`) que la Phase 1 et le TP1, pour rester comparable.
- Encodage `encode(m) = m·⌊q/2⌋` (étire le bit vers 2 pôles opposés de `Z_q`), suivant
  exactement la formule de la section 4.3 du plan de projet.
- `Encrypt`/`Decrypt` d'un bit (construction Regev simplifiée) : vérifiés sur `m=0` et `m=1`
  individuellement, puis sur **500 essais** aléatoires avec le bruit nominal
  (`e ∈ {-1,0,1}`) -- **100 % de succès**.
- Test de robustesse : même protocole avec un bruit volontairement plus large
  (`e` jusqu'à ±6) -- le taux de succès chute à **75.8 %**, illustrant concrètement le
  compromis bruit/sécurité annoncé en section 5 du plan de projet (mesuré précisément en
  Phase 3).
- Diagramme de la zone de décision (`results/lwe/decrypt_zones.png`) montrant où atterrit le
  résultat brut du déchiffrement par rapport aux deux zones `m=0`/`m=1` (avec le bouclage
  mod `q` explicitement visualisé).

Tout suit exactement la construction du plan de projet (`Lattice_Crypto_Lab_Project.pdf`,
section 4), elle-même une instanciation directe du chiffrement de Regev (Chapitre 1 §8.4).

### Ce qui a été fait (Phase 3)

- Méthode : pour chaque amplitude de bruit testée, une **clé fraîche** (nouveaux `A`, `s`, `e`)
  est régénérée à **chaque essai** (`N=1000` essais/niveau, au-delà des `N≥500` demandés) --
  pour mesurer le comportement *moyen* à ce niveau de bruit plutôt qu'un seul tirage
  potentiellement chanceux.
- Balayage complet sur 11 amplitudes de bruit (`1` à `15`), taux de succès mesuré (pas recopié)
  à chaque niveau.
- Les 4 niveaux qualitatifs du plan de projet mesurés : **faible** (99.6 %), **moyen** (81.7 %),
  **élevé** (55.7 %), **très élevé** (51.4 %, proche de 50 % = deviner au hasard).
- Graphique taux de succès vs amplitude (`results/lwe/noise_vs_success.png`), avec la ligne de
  référence à 50 % (aucune information utile).
- Interprétation explicite du compromis bruit/sécurité, reliée au choix des paramètres dans
  Kyber/ML-KEM (Chapitre 1 §9-10) et à la croissance du bruit en FHE (Chapitre 2 §5).

Tout suit exactement la méthode demandée en section 5 du plan de projet.

### Ce qui a été fait (Phase 4)

- **4a -- ECDSA de base** (`02_ecdsa/02_ecdsa_basics.ipynb`) : KeyGen/Sign/Verify réimplémentés à
  la main (formules exactes, section 7) sur la vraie courbe `secp256k1` (via la bibliothèque
  `ecdsa` pour l'arithmétique de point) -- pas un appel boîte noire. Vérifié : signature valide
  acceptée, message modifié rejeté, mauvaise clé publique rejetée.
- **4b -- Hypothèse A, nonce réutilisé** (`03_ecdsa_nonce_reuse/03_nonce_reuse_attack.ipynb`) :
  deux signatures avec le même `k` (bug simulé), récupération de `k` puis `d` par résolution
  directe d'un système 2×2 mod `q` (section 8) -- **aucune lattice, aucun LLL**. Validation
  complète (section 11) : `Q=d·G` recalculée identique à l'originale, signature forgée avec `d`
  récupéré vérifiée contre la vraie clé publique. Cas réels analogues : Sony PS3 (2010),
  Android/Bitcoin (2013).

### Ce qui a été fait (Phase 5 -- objectif avancé)

- **Réduction ECDSA → HNP** (section 9.1) implémentée : `a_i=h_i s_i^{-1}`, `b_i=r_i s_i^{-1}`,
  `c_i=a_i-K_i`, avec `K_i` = bits de poids fort connus du nonce `k_i`.
- **Construction de lattice** (dimension `m+1`, plongement de Kannan) **re-dérivée et déboguée
  empiriquement** -- la section 9.2 du plan de projet prévient explicitement que les constantes
  de Nguyen-Shparlinski (2002) sont délicates à transcrire sans l'article sous les yeux ; un
  premier essai avait une erreur de signe, repérée sur un petit exemple jouet (`q` à 4 chiffres,
  solution vérifiable à la main) avant de passer à l'échelle réelle. Détail complet dans
  `notes/technical_notes.md`.
- **LLL via SageMath/Docker** (`M.LLL(transformation=True)`) pour lire directement la
  combinaison gagnante (donc `d`) depuis la matrice de transformation, sans réimplémenter Babai.
- **Succès mesuré** : `m=6` signatures, `ell=150` bits de `k` connus sur 256 (secp256k1) → clé
  privée complète récupérée et validée (`Q` recalculée + signature de test vérifiée).
- **Échec volontaire et propre documenté** : mêmes paramètres mais `ell=30` bits connus → LLL ne
  trouve aucun candidat exploitable (`coeff_cible=0`) -- illustre concrètement pourquoi la
  validation (section 11) n'est jamais une formalité.
- Lien explicite avec le Chapitre 1 §5.1 (« LLL en pratique ») : HNP-sur-ECDSA rejoint
  Coppersmith, Boneh-Durfee et le sac à dos Merkle-Hellman dans la même famille d'attaques.

### Ce qui a été fait (Phase 6 -- finalisation)

- `notebooks/demo_complete.ipynb` : les 3 démonstrations du plan de projet (section 15) réunies
  dans un seul notebook condensé, pensé pour être (ré)exécuté **en direct** pendant la
  présentation orale -- chaque section est indépendante.
- `notes/technical_notes.md` : plan de présentation suggéré, répartition des rôles, et réponses
  préparées aux questions techniques attendues (choix de paramètres, construction de la lattice
  HNP, limites connues).
- Toutes les Phases 1 à 5 relancées une dernière fois de bout en bout sans erreur
  (`--execute --inplace`), exports HTML/PDF à jour pour chaque notebook.

**Statut global : les 6 phases du plan de projet sont terminées, y compris l'objectif avancé
(Phase 5, HNP + LLL).**
#   L a t t i c e _ L W E - M i n i - K y b e r 
 
 
