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

## Montando JSON das jurisdições

```sql
-- DROP SCHEMA IF EXISTS test CASCADE;
-- CREATE SCHEMA IF NOT EXISTS test; 
-- CREATE VIEW test.list_select AS
WITH list_select AS (
  SELECT country, jsonb_object_agg(state,cities) as jur
  FROM (
    SELECT country,
         state, -- array_agg(DISTINCT state) as states
         --array_agg(jsonb_build_object(isolabel_ext,city)) as cities
         array_agg(city) as cities
    FROM  (
      SELECT substr(isolabel_ext,1,2) as country,
           substring(isolabel_ext from '(?<=\-)[^\-]+') as state,
           substring(isolabel_ext from '[^\-]+$') as city,
           isolabel_ext
      FROM optim.jurisdiction -- full
      -- FROM (select distinct isolabel_ext  from libosmcodes.coverage where isolabel_ext>'') t0
      WHERE isolabel_ext ~ '^(BR|CO|EC|UY)\-[^\-]+\-' 
    ) t1 
    group by 1,2 order by 1,2
  ) t2
  GROUP BY 1
  ORDER BY 1
)
SELECT  volat_file_write( 
          '/tmp/jurisdictions_select.js', 
          --jsonb_pretty( jsonb_object_agg(country,jur) )
          jsonb_object_agg(country,jur)::json::text
        )
FROM list_select;
```
```bash
sudo chmod 766 /tmp/jurisdictions_select.js
sudo chown postgres:www-data /tmp/jurisdictions_select.js
sudo mv /tmp/jurisdictions_select.js /var/www/osm.codes
# prepends const:
sudo sed -i  '1s;^;const jurisdictions=;' /var/www/osm.codes/jurisdictions_select.js
```

## endpoints
Ver antiga em https://github.com/osm-codes/WS/blob/main/src/conf.nginx

