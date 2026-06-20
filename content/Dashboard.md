# Dashboard
# Dashboard

```dataview
TABLE fecha, municipio, categoria, descripcion
FROM "" 
WHERE tipo = "efeméride" AND file.name != "Plantilla Efemeride"
SORT fecha DESC
```
```dataview
TABLE fecha, municipio, categoria, descripcion
FROM ""
WHERE tipo = "efeméride"
SORT fecha DESC
```