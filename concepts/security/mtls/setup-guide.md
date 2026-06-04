# mTLS Setup Guide — Step by Step

End-to-end guide: from creating a CA to configuring services with mutual TLS.

---

## Overview of Steps

```
1. Create Root CA
2. Create Intermediate CA (optional but recommended)
3. Generate server certificate
4. Generate client certificate
5. Configure server to require client certs
6. Configure client to present its cert
7. Test the connection
8. Automate rotation
```

---

## Step 1: Create a Root CA

The Root CA is the trust anchor. Keep its private key offline/secured.

```bash
# Generate Root CA private key
openssl genrsa -aes256 -out root-ca.key 4096

# Create Root CA certificate (valid 10 years)
openssl req -new -x509 -sha256 -days 3650 \
  -key root-ca.key \
  -out root-ca.crt \
  -subj "/C=US/O=MyOrg/CN=MyOrg Root CA"
```

> **Production alternative**: Use a managed CA — AWS ACM PCA, HashiCorp Vault PKI, or Google CAS. Skip manual key
> generation entirely.

---

## Step 2: Create an Intermediate CA

Isolates the root. If intermediate is compromised, revoke it without replacing root.

```bash
# Generate Intermediate CA key
openssl genrsa -out intermediate-ca.key 4096

# Create CSR
openssl req -new -sha256 \
  -key intermediate-ca.key \
  -out intermediate-ca.csr \
  -subj "/C=US/O=MyOrg/CN=MyOrg Intermediate CA"

# Sign with Root CA (valid 5 years)
openssl x509 -req -sha256 -days 1825 \
  -in intermediate-ca.csr \
  -CA root-ca.crt \
  -CAkey root-ca.key \
  -CAcreateserial \
  -out intermediate-ca.crt \
  -extfile <(printf "basicConstraints=critical,CA:TRUE,pathlen:0\nkeyUsage=critical,keyCertSign,cRLSign")

# Create certificate chain file
cat intermediate-ca.crt root-ca.crt > ca-chain.crt
```

---

## Step 3: Generate Server Certificate

```bash
# Server key
openssl genrsa -out server.key 2048

# Server CSR with SAN (Subject Alternative Name)
openssl req -new -sha256 \
  -key server.key \
  -out server.csr \
  -subj "/C=US/O=MyOrg/CN=payment-service" \
  -addext "subjectAltName=DNS:payment-service,DNS:payment-service.default.svc.cluster.local,IP:10.0.1.5"

# Sign with Intermediate CA (valid 1 year)
openssl x509 -req -sha256 -days 365 \
  -in server.csr \
  -CA intermediate-ca.crt \
  -CAkey intermediate-ca.key \
  -CAcreateserial \
  -out server.crt \
  -extfile <(printf "subjectAltName=DNS:payment-service,DNS:payment-service.default.svc.cluster.local,IP:10.0.1.5\nkeyUsage=critical,digitalSignature,keyEncipherment\nextendedKeyUsage=serverAuth")
```

---

## Step 4: Generate Client Certificate

Same process, but with `clientAuth` extended key usage.

```bash
# Client key
openssl genrsa -out client.key 2048

# Client CSR
openssl req -new -sha256 \
  -key client.key \
  -out client.csr \
  -subj "/C=US/O=MyOrg/CN=order-service"

# Sign with Intermediate CA
openssl x509 -req -sha256 -days 365 \
  -in client.csr \
  -CA intermediate-ca.crt \
  -CAkey intermediate-ca.key \
  -CAcreateserial \
  -out client.crt \
  -extfile <(printf "keyUsage=critical,digitalSignature\nextendedKeyUsage=clientAuth")
```

---

## Step 5: Configure the Server

### Go

```go
package main

import (
	"crypto/tls"
	"crypto/x509"
	"log"
	"net/http"
	"os"
)

func main() {
	caCert, _ := os.ReadFile("ca-chain.crt")
	caPool := x509.NewCertPool()
	caPool.AppendCertsFromPEM(caCert)

	tlsConfig := &tls.Config{
		ClientCAs:  caPool,
		ClientAuth: tls.RequireAndVerifyClientCert, // enforce mTLS
		MinVersion: tls.VersionTLS13,
	}

	server := &http.Server{
		Addr:      ":8443",
		TLSConfig: tlsConfig,
	}

	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		cn := r.TLS.PeerCertificates[0].Subject.CommonName
		w.Write([]byte("Hello, " + cn))
	})

	log.Fatal(server.ListenAndServeTLS("server.crt", "server.key"))
}
```

### Nginx

```nginx
server {
    listen 8443 ssl;

    ssl_certificate         /etc/certs/server.crt;
    ssl_certificate_key     /etc/certs/server.key;
    ssl_client_certificate  /etc/certs/ca-chain.crt;
    ssl_verify_client       on;  # require client cert
    ssl_protocols           TLSv1.3;

    location / {
        # Pass client identity to upstream
        proxy_set_header X-Client-CN $ssl_client_s_dn_cn;
        proxy_pass http://upstream;
    }
}
```

---

## Step 6: Configure the Client

### Go

```go
package main

import (
	"crypto/tls"
	"crypto/x509"
	"fmt"
	"io"
	"net/http"
	"os"
)

func main() {
	cert, _ := tls.LoadX509KeyPair("client.crt", "client.key")

	caCert, _ := os.ReadFile("ca-chain.crt")
	caPool := x509.NewCertPool()
	caPool.AppendCertsFromPEM(caCert)

	client := &http.Client{
		Transport: &http.Transport{
			TLSClientConfig: &tls.Config{
				Certificates: []tls.Certificate{cert},
				RootCAs:      caPool,
				MinVersion:   tls.VersionTLS13,
			},
		},
	}

	resp, _ := client.Get("https://payment-service:8443/")
	body, _ := io.ReadAll(resp.Body)
	fmt.Println(string(body))
}
```

### curl (for testing)

```bash
curl --cert client.crt --key client.key --cacert ca-chain.crt \
  https://payment-service:8443/
```

---

## Step 7: Verify the Setup

```bash
# Check cert details
openssl x509 -in server.crt -text -noout

# Test connection with full handshake debug
openssl s_client -connect payment-service:8443 \
  -cert client.crt -key client.key -CAfile ca-chain.crt

# Verify cert chain
openssl verify -CAfile ca-chain.crt server.crt
openssl verify -CAfile ca-chain.crt client.crt
```

Expected: handshake completes, `Verify return code: 0 (ok)`.

---

## Step 8: Automate Certificate Rotation

### Option A: cert-manager (Kubernetes)

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: payment-service
spec:
  secretName: payment-service-tls
  duration: 24h
  renewBefore: 8h
  issuerRef:
    name: internal-ca
    kind: ClusterIssuer
  commonName: payment-service
  dnsNames:
    - payment-service
    - payment-service.default.svc.cluster.local
  usages:
    - server auth
    - client auth
```

### Option B: HashiCorp Vault PKI

```bash
# Enable PKI engine
vault secrets enable pki
vault secrets tune -max-lease-ttl=87600h pki

# Configure root
vault write pki/root/generate/internal \
  common_name="MyOrg Root CA" ttl=87600h

# Create role for services
vault write pki/roles/service-role \
  allowed_domains="svc.cluster.local" \
  allow_subdomains=true \
  max_ttl=24h

# Issue cert (services call this on startup / via sidecar)
vault write pki/issue/service-role \
  common_name="payment-service.default.svc.cluster.local" \
  ttl=24h
```

### Option C: Service Mesh (Istio)

Zero config — Istio injects certs automatically:

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: default
spec:
  mtls:
    mode: STRICT  # enforce mTLS for all services in namespace
```

---

## Buy vs Generate — When to Use What

| Scenario                         | Approach                                                         |
|----------------------------------|------------------------------------------------------------------|
| Internal service-to-service      | Self-signed CA (Steps 1–4)                                       |
| Regulated / audited environments | Managed CA (Vault, AWS ACM PCA)                                  |
| Public-facing mTLS (rare)        | Public CA (DigiCert, Let's Encrypt doesn't support client certs) |
| Kubernetes-native                | cert-manager + internal CA                                       |
| Already using service mesh       | Let the mesh handle it (Istio, Linkerd)                          |

> You almost never need to **buy** certs for mTLS. It's internal traffic — a private CA you control is the standard
> approach.

---

## Common Pitfalls

| Issue                        | Fix                                                                     |
|------------------------------|-------------------------------------------------------------------------|
| `certificate unknown` error  | Client/server not trusting the same CA chain                            |
| `bad certificate`            | Wrong extended key usage (need `clientAuth` on client cert)             |
| Cert expired silently        | Automate rotation, monitor expiry with alerts                           |
| SAN mismatch                 | Ensure DNS/IP in SAN matches how the service is addressed               |
| Forgot intermediate in chain | Always send full chain: `cat service.crt intermediate.crt > bundle.crt` |
