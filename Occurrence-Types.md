# Ocurrence Types

### List Occurrence Types
    url: http://104.131.99.239:5050/api/occurrence-types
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
           "name": "Furto 2",
           "description": "Furto é o ato de retirar algo que pertence por direito a outra pessoa, contra a vontade desta, mas sem o uso de violência contra a vítima. 2",
           "created_at": "2018-10-10 22:47:05"
        }