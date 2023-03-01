I've encountered some records (older, or possibly because of the particular department?) where you have "creator" listed as: [Lastname, firstname], but no "statedAs" column populated. Facet those records, chomp any trailing whitespace or characters using "Edit Cells", then run this JSON history: 



[
  {
    "op": "core/text-transform",
    "engineConfig": {
      "facets": [
        {
          "type": "list",
          "name": "statedAs",
          "expression": "value",
          "columnName": "statedAs",
          "invert": false,
          "omitBlank": false,
          "omitError": false,
          "selection": [],
          "selectBlank": true,
          "selectError": false
        }
      ],
      "mode": "row-based"
    },
    "columnName": "creator",
    "expression": "grel:value.split(\", \").reverse().join(\" \")",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10,
    "description": "Text transform on cells in column creator using expression grel:value.split(\", \").reverse().join(\" \")"
  },
  {
    "op": "core/text-transform",
    "engineConfig": {
      "facets": [
        {
          "type": "list",
          "name": "statedAs",
          "expression": "value",
          "columnName": "statedAs",
          "invert": false,
          "omitBlank": false,
          "omitError": false,
          "selection": [],
          "selectBlank": true,
          "selectError": false
        }
      ],
      "mode": "row-based"
    },
    "columnName": "statedAs",
    "expression": "join ([coalesce(cells['statedAs'].value,''),coalesce(cells['creator'].value,'')],'')",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10,
    "description": "Text transform on cells in column statedAs using expression join ([coalesce(cells['statedAs'].value,''),coalesce(cells['creator'].value,'')],'')"
  }
]