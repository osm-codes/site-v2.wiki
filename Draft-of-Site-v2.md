The OSMcodes infrastructure is under testing and construction.

## Lembrete sobre a infraestrutura disponivel

Possuem grade: BR, CO, EC, UY

Possuem geometria de municípios: AmLatina,

country |  n_geom
--------|------
BO      |  334
 BR      | 5570
 CL      |  345
 CO      | 1117
 EC      |  221
 PE      |  194
 SR      |   63
 UY      |  655
 VE      |  349

## Monstando JSONs de seleção HTML

```sql
select jsonb_object_agg(substr(isolabel_ext,4),1) FROM optim.jurisdiction WHERE isolabel_ext ~ '^BR\-..$';
```