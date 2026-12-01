# Launchpad (LPD)

**Package:** simply-org-manager-lp (SOMLP, proposed)  
**Default phase:** Phase 1 - Launchpad + Cases

Central landing page with app launch tiles across all orgs.

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| LPD-01 | **Landing page.** Lightning app and home page showing launch tiles for every org and app the user may reach. | Must | 1 |
| LPD-02 | **Tile types.** Tile types: Salesforce org, Lightning app inside an org, external URL; each with icon, description and environment badge. | Must | 1 |
| LPD-03 | **Tile visibility rules.** Tile visibility by Hub permission set, public group, org group, or confirmed access from the Access module. | Must | 1 |
| LPD-04 | **SSO-aware launch.** Launch through My Domain URL or an SSO deep link (IdP-initiated URL) per org. | Must | 1 |
| LPD-05 | **Locked tiles with request access.** Locked tiles for orgs the user lacks, with a "Request access" action that opens the Access flow. | Must | 2 |
| LPD-06 | **Favourites, search, recents.** Favourites, search and recently used tiles. | Should | 1 |
| LPD-07 | **Org status banners.** Org status banners: maintenance windows and release freezes from Release, major incidents from Cases. | Should | 3 |

Priorities use MoSCoW. Requirement IDs are stable once merged: never renumber, mark removed requirements as `Withdrawn`.
