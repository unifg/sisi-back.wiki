# Occurrence Reports

### List Occurrence Reports
    url: http://104.131.99.239:5050/api/occurrence-reports
    method: GET
    header: 
        bearer: Content-Type:application/json
        Accept:application/json
        Authorization:Bearer {{token}}

### Create Occurrence Reports
    url: http://104.131.99.239:5050/api/occurrence-reports
    method: POST
    header: 
        bearer: Content-Type:application/json
        Accept:application/json
        Authorization:Bearer {{token}}
    body:
        {
           "title": "Fui roubado na frente de casa.",
           "story": "Dois meliantes numa bicicleta armados.",
           "occurrence_date": "2018-10-01",
           "occurrence_time": "10:30",
           "coordinates": "41.40338, 2.17403",
           "police_report": false,
           "estimated_loss": "680.00",
           "occurrence_type_id": "2",
           "zone_id": "1"	
        }