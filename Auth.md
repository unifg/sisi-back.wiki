## Auth

### Autenticar   
    url: http://104.131.99.239:5050/oauth/token
    method: POST   
    body:
        {
            "grant_type": "password",   
            "client_id": 2,   
            "client_secret": "g422Ugg1VaW9UcXaqrUKe6hJNb7tETtViB9AtY4X",   
            "username": user_email,   
            "password": user_password,   
            "scope": "*"
        }