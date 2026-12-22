# CC4 part 2

A reaction test that runs in the browser and talks to an Arduino / ESP32 board over the Web Serial API. A colour appears on screen and you press the matching button on the board as fast as you can. The page keeps a scoreboard and shows your average reaction time. A photoresistor can be recalibrated from the page, and background music plays while you play.

A small Express server serves the page. For local development it runs over HTTPS (Web Serial needs a secure context), so generate a certificate first:

```
openssl req -x509 -out localhost.crt -keyout localhost.key \
  -newkey rsa:2048 -nodes -sha256 \
  -subj '/CN=localhost' -extensions EXT -config <( \
   printf "[dn]\nCN=localhost\n[req]\ndistinguished_name = dn\n[EXT]\nsubjectAltName=DNS:localhost\nkeyUsage=digitalSignature\nextendedKeyUsage=serverAuth")
```