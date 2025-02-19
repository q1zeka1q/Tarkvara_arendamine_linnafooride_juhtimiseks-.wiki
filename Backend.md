# Backend
## Kasutatud tehnoloogiad:

- Flask (Python) või Node.js (Express.js) – API-de haldamiseks
- WebSocket – reaalajas ühenduste hoidmine
- REST API – fooride juhtimine ja liiklusandmete haldamine

## Peamised API lõpupunktid:

- GET /traffic-lights – tagastab kõigi fooride staatuse
- POST /control-light/{id} – muudab konkreetse foori signaali
- GET /traffic-data – tagastab reaalajas liiklusandmed