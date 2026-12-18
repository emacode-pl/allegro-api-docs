---
layout: default
---

# EDAXO’s use of the Allegro REST API

EDAXO uses the Allegro REST API to connect its own seller accounts to its internal
sales, fulfilment and reporting systems. The integration keeps offers up to date
and helps our teams process orders, arrange deliveries and reconcile sales.

## What the integration does

Each workflow uses the permissions it needs for the connected account.
The main OAuth scopes are listed below.

| Workflow | How we use Allegro data | OAuth scopes |
| --- | --- | --- |
| Offers | Read product listings and update prices, stock levels and offer details. | `allegro:api:sale:offers:read`, `allegro:api:sale:offers:write` |
| Orders | Import orders and delivery details, update fulfilment status and attach invoices. | `allegro:api:orders:read`, `allegro:api:orders:write` |
| Shipping | Create shipments, retrieve labels and check shipment status. | `allegro:api:shipments:read`, `allegro:api:shipments:write` |
| Reporting | Read fees and charges to reconcile sales costs. | `allegro:api:billing:read` |

## Contact

For questions about the integration or its API traffic, contact the EDAXO IT
team at [it@edaxo.pl](mailto:it@edaxo.pl).
