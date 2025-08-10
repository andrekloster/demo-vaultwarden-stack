# demo-vaultwarden-stack

## Voraussetzungen

Für dieses Demo Setup setzen wir folgende Dinge voraus:

- Linux-VM mit Docker installiert
- DNS (`vaultwarden.meinedomain.de`) zeigt auf die IP vom Linux/Vaultwarden Hosts

Der Schritt mit der eigenen Root CA ist optional, falls eine externe Root CA bereits vorhanden ist.

## Vorbereitungen

### TLS

#### Demo Root CA erstellen

Stelle sicher, dass das `ssl` Arbeitsverzeichnis vorhanden ist

```shell
SSL_DIR="ssl"
mkdir "${SSL_DIR}" || true
```

Erstelle die OpenSSL Konfiguration für die Root CA `$SSL_DIR/openssl_ca.conf`

```ini
[ x509_ca_ext ]
subjectKeyIdentifier   = hash
basicConstraints       = critical,CA:TRUE,pathlen:0
keyUsage               = critical,keyCertSign,cRLSign
certificatePolicies    = anyPolicy
```

Erstelle die Root CA RSA-Private-Key

```shell
openssl genpkey -algorithm 'RSA' -pkeyopt 'rsa_keygen_bits:4096' -aes128 -out "$SSL_DIR/root_ca_key.pem"
```

Erstelle CSR für das Root-CA Zertifikat

```shell
openssl req -new -key "$SSL_DIR/root_ca_key.pem" -sha256 -out "$SSL_DIR/req_ca.csr" -subj "/C=DE/ST=Berlin/L=Berlin/O=TestOrg/OU=Test/CN=Demo Root CA G1"
```

Generiere das Root CA Zertifikat mit einer eindeutigen Seriennummer

```shell
SSL_CURRENT_CA_ID=$(openssl rand -hex 8 | awk '{ print toupper($0) }')
openssl x509 -req -in "$SSL_DIR/req_ca.csr" \
  -extfile "$SSL_DIR/openssl_ca.conf" \
  -extensions 'x509_ca_ext' \
  -days '820' \
  -signkey "$SSL_DIR/root_ca_key.pem" \
  -sha256 \
  -out "$SSL_DIR/root_ca_cert.pem" \
  -set_serial $(echo "${SSL_CURRENT_CA_ID}" | awk '{printf "%u\n", "0x"$0}')
```

Überprüfe Root CA Zertifikat

```shell
openssl x509 -noout -text -in "$SSL_DIR/root_ca_cert.pem"
```

#### Server CSR für Vaultwarden erstellen

Erstelle eine OpenSSL Konfiguration für das Server Zertifikat `$SSL_DIR/openssl_server.conf`

```ini
[ x509_ext ]
basicConstraints         = critical,CA:FALSE
subjectKeyIdentifier     = hash
authorityKeyIdentifier   = keyid:always
keyUsage                 = critical,nonRepudiation,digitalSignature,keyEncipherment
subjectAltName           = @server_alt_names
extendedKeyUsage         = serverAuth

[ server_alt_names ]
DNS.1 = vaultwarden.meinedomain.com
DNS.2 = vaultwarden
```

```shell
openssl genpkey -algorithm 'RSA' -pkeyopt 'rsa_keygen_bits:4096' -out "$SSL_DIR/server_key.pem"
```

```shell
openssl req -new -key "$SSL_DIR/server_key.pem" -sha256 -out "$SSL_DIR/req_server.csr" -subj '/C=DE/ST=Berlin/L=Berlin/O=TestOrg/OU=Test/CN=vaultwarden.meinedomain.com'
```

```shell
openssl req -noout -text -in "$SSL_DIR/req_server.csr"
```

#### Server Zertifikat mit der Root CA generieren

```shell
openssl x509 -req -in "$SSL_DIR/req_server.csr" \
    -days '397' \
    -extfile "$SSL_DIR/openssl_server.conf" \
    -extensions 'x509_ext' \
    -CA "$SSL_DIR/root_ca_cert.pem" \
    -CAkey "$SSL_DIR/root_ca_key.pem" \
    -CAcreateserial \
    -sha256 \
    -out "$SSL_DIR/server_cert.pem"
```

```shell
openssl x509 -noout -text -in "$SSL_DIR/server_cert.pem"
```

### Vaultwarden

Erstelle eine .env Datei mit dem Admin Token für Vaultwarden

```
export ADMIN_PASS=admin12345 # ANPASSEN!
HASH=$(docker run --rm alpine:latest sh -c "apk add --no-cache argon2 openssl > /dev/null 2>&1 && echo -n ${ADMIN_PASS} | argon2 \"\$(openssl rand -base64 32)\" -e -id -k 65540 -t 3 -p 4")
echo "ADMIN_TOKEN='$HASH'" > .env
```

Anschließend starten wir den Docker Compose Stack

```shell
docker compose up -d
docker ps -a
```

Nachdem wir sichergestellt haben, dass die Container laufen, können wir Vaultwarden über den Reverse Proxy aufrufen: `https://vaultwarden.meindomain.com`
