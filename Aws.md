Se lanza la instancia

Se baja el .pem

Luego en una ssh se asegura que el pem tenga permisos 400

`chmod 400 awsTierTest1.pem`

Luego se conecta por ssh

`ssh -i awsTierTest1.pem ubuntu@54.210.47.251`