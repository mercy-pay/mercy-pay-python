# Journal des changements

## 0.3.0 (9 décembre 2026)

- Nouveau moyen de paiement `"mercy_wallet"` : sur `client.payments.create()`, les devis de frais et les sessions de paiement (`payment_method_types`, `preferred_payment_method`). Le client valide dans son application Mercy Wallet, sans frais pour lui.
- `next_action.type` peut valoir `wallet_approval`, avec `approval_url` (à ouvrir sur le téléphone ou à montrer en QR code) et `expires_at` (15 minutes).
- Nouveau : `client.top_ups` (recharger le solde d'un partenaire de transfert) et `client.payout_batches` (jusqu'à 100 retraits en un appel).
- Nouveau : `client_reference`, `sender`, `recipient` et `purpose` sur les retraits, `to_provider` sur les virements entre soldes.
- Nouveau : `payment_links.duplicate()` et `payment_links.unarchive()` sur les liens de paiement.
- Nouveaux événements : `payout.created` et `payout.processing`.

## 0.2.0 (18 novembre 2026)

- Arguments typés pour chaque méthode (`TypedDict`), générés depuis la référence de l'API. Nouvelle dépendance : `typing-extensions`.
- Nouveau : `mercy_pay.embed_domains`, pour les sites autorisés du paiement intégré.
- Nouveau : `mercypay.catalog` (pays, opérateurs, types d'événements).
- Nouveau : `payments.wait_for_final_status()` et `checkout_sessions.wait_for_completion()`, aussi en async.
- Nouveau : `test_helpers.mobile_money_numbers()` et `test_helpers.mobile_money_number()`.

## 0.1.0 (16 novembre 2026)

- Première version : client pour toute l'API v1, pagination, erreurs typées, nouvelles tentatives et vérification des webhooks.
