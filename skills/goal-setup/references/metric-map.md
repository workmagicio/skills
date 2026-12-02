# Goal KPIs — plain names and lift test counterparts

`goal-set` accepts these attribution KPIs. `_all` = all sales channels, `_dtc` = the brand's own store
only. Say the plain name to the user; send the id to the tool.

| `metric` | Say to the user | Better when | Lift test result for `set_from_test` (`lift-test-readout` field) |
|-|-|-|-|
| `roas_all` / `roas_dtc` | ROAS | higher | `iroas` (Incr. ROAS) |
| `cost_per_order_all` / `cost_per_order_dtc` | Cost per order | lower | `icpa` (Cost per incr. order) |
| `nc_roas_all` / `nc_roas_dtc` | New-customer ROAS | higher | `nc_iroas` (Incr. new customer ROAS) |
| `ads_attributed_cac_all` / `ads_attributed_cac_dtc` | New-customer cost (CAC) | lower | `nc_icpa` (Incr. CAC) |
| `poas_dtc` | POAS (profit on ad spend) | higher | none — ask the user for the incremental value |
| `nc_poas_dtc` | New-customer POAS | higher | none — ask the user for the incremental value |

Readout rows are per sales platform: use the DTC row for a `_dtc` KPI and the Combined row for an
`_all` KPI. If the test has no row for that scope, ask the user how to proceed.

Not available here (financial goals, read-only through `goal-get`): `mer`, `nc_mer`, `total_cac` →
the Goals page in WorkMagic.
