The CSVs with data included here were created on 2026-01-20.

The layer with ArcGIS parcel data is [this one](https://fnsb.maps.arcgis.com/home/item.html?id=1237ad10e0434e498dbec7843c065c05).

Click Export Data on the right to download a CSV.

All PANs on that list can be searched for and found on the FNSB map.

To get the PANs and relationships from Vault, run this for the parents:

```sql
SELECT pcr_ppdid_parent, rid_desc
FROM parent_child_relation
         JOIN Reference_Item_Definition ON rid_recordid = pcr_ridid_relation
WHERE pcr_deldate IS NULL
```

and for the children:

```sql
SELECT pcr_ppdid_child, rid_desc
FROM parent_child_relation
         JOIN Reference_Item_Definition ON rid_recordid = pcr_ridid_relation
WHERE pcr_deldate IS NULL
```

Export a CSV _without_ a header.
