[🇬🇧 English](README.md) · 🇫🇷 Français

# UHQ Addon — Promo Codes

Codes promo **entièrement personnalisables** pour [UHQ Panel OS](https://github.com/BloumeSAS/UHQ-Panel-OS) :

- 🎁 **Codes cadeau** (crédit) : ajoutent un montant au solde [Wallet](https://github.com/BloumeSAS/UHQ-Addon-Wallet) du client.
- 💳 **Bonus de recharge** : % et/ou montant fixe offert quand le client recharge son solde (Wallet + [Orders](https://github.com/BloumeSAS/UHQ-Addon-Orders)).
- 🛒 **Réductions boutique** : % et/ou montant fixe sur une commande Orders.
- Conditions : dates, utilisations totales / par client, montant min/max, nombre d'articles, produits ciblés ou exclus, moyens de paiement, première commande, public visé (e-mails, domaines, comptes), plafond d'avantage.
- Génération de codes **en lot** (cartes cadeau à usage unique), historique des utilisations, export CSV.

Nécessite l'addon **Wallet**. Fonctionne embarqué dans le panel (Extensions → Activer) ou en déploiement séparé (voir `docker-compose.yml`).

## Variables d'environnement
| Variable | Défaut | Rôle |
|---|---|---|
| `PORT` | `3105` | Port d'écoute |
| `PANEL_URL` | `http://localhost:8000` | URL du panel (vérification des jetons) |
| `PANEL_API_KEY` | — | Clé API du panel (appels internes, sauvegarde) |
| `WALLET_URL` | — | URL de l'addon Wallet |
| `DB_PATH` | `./promocodes-data.json` | Fichier de données |

Licence MIT — © Bloume SAS

## 💛 Sponsors

UHQ Panel OS, ses extensions et BloumeID sont gratuits et open source. Les sponsors financent les serveurs de test, l'hébergement et le temps de développement.

<p align="center">
<a href="https://github.com/sponsors/BloumeSAS"><img src="https://uhq-panel-os-docs.bloume.fr/sponsors.svg" alt="Sponsors" width="800" /></a>
</p>

<p align="center">

[![Sponsor](https://img.shields.io/badge/Sponsor-BloumeSAS-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/BloumeSAS)

</p>

La liste se met à jour automatiquement depuis [GitHub Sponsors](https://github.com/sponsors/BloumeSAS) — voir [tous les sponsors et paliers](https://uhq-panel-os-docs.bloume.fr/sponsors). Contact : sponsor@bloume.fr

