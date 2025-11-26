# **Proyecto de Infraestructura en Raspberry Pi (Plataformas I)**

## Despliegue de Infraestructura de Red, DNS, DHCP, HTTPS y Monitoreo

### **Raspberry Pi – Administración de Plataformas I (Proyecto Final)**

Este proyecto implementa una infraestructura completa en una Raspberry Pi usando **Docker**, enfocada en servicios de red, seguridad, monitoreo y DNS interno.
Cumple con todos los requisitos de la materia **Administración de Plataformas I**, incluyendo:

* DHCP con reservas por MAC
* DNS interno con dominio
* Reverse proxy HTTPS con CA interna
* Web server local
* NTP en host
* Monitoreo centralizado (Prometheus + Grafana + Exporters)
* Certificados TLS internos
* Dashboards funcionales

La Raspberry Pi funciona como núcleo de servicios para la red LAN `192.168.1.0/24`.

---

# **1. Infraestructura desplegada**

## 🖥 Hardware y red

| Elemento                   | IP           | Descripción                |
| -------------------------- | ------------ | -------------------------- |
| Router/AP                  | 192.168.1.1  | Salida a internet          |
| Raspberry Pi (host Docker) | 192.168.1.2  | Servidor principal         |
| Dispositivo Web            | 192.168.1.10 | Expone puertos 8123 y 5050 |
| Dispositivo Extra          | 192.168.1.11 | Sin servicios              |

**Pool DHCP:** `192.168.1.100 – 192.168.1.200`

---

# **2. Servicios implementados**

### ✔ DHCP (Kea DHCP4)

* Corre en modo `network_mode: host`
* Ofrece:

  * Router: `192.168.1.1`
  * DNS: `192.168.1.2`
  * NTP: `192.168.1.2`
* Reservas por MAC:

  * Raspberry Pi → `192.168.1.2`
  * LinkStar → `192.168.1.10`
  * Node2 → `192.168.1.11`

---

### ✔ DNS interno (CoreDNS)

Resuelve:

```
www.grannycloud.com      → 192.168.1.2
www.mesa-ami.com         → 192.168.1.2
www.sync-mesa-ami.com    → 192.168.1.2
```

Forwarders externos: `192.168.170.20`, `192.168.170.30`. 

---

### ✔ Reverse Proxy HTTPS (Nginx)

Expone:

* Puerto 80 → redirección a HTTPS
* Puerto 443 → TLS real usando **CA interna**

Backends:

| Dominio                                               | Backend                    |
| ----------------------------------------------------- | -------------------------- |
| [www.grannycloud.com](http://www.grannycloud.com)     | `http://web_pi:8080`       |
| [www.mesa-ami.com](http://www.mesa-ami.com)           | `http://192.168.1.10:8123` |
| [www.sync-mesa-ami.com](http://www.sync-mesa-ami.com) | `http://192.168.1.10:5050` |

### ✔ Certificados

Generados vía OpenSSL:

* `ca.crt`, `ca.key`
* Certs individuales para cada dominio
* La CA debe instalarse en clientes LAN

---

### ✔ Web local

Directorio:

```
platforms/web/site/index.html
```

---

### ✔ NTP (host)

El host usa **chrony**, que:

* Se sincroniza con servidores externos
* Funciona como servidor NTP para la LAN
* Contenedores heredan su tiempo automáticamente

---

### ✔ Monitoreo Completo

Incluye:

#### Exporters

* `node_exporter` → Métricas del host
* `cAdvisor` → Métricas de contenedores Docker
* `blackbox_exporter` → Pruebas HTTP/DNS externas

#### Prometheus

Scrapea:

* node_exporter
* cadvisor
* blackbox_exporter

Archivo:
`platforms/monitoring/prometheus/prometheus.yml`

#### Grafana

Dashboards incluidos:

* Node Exporter Full
* Docker Overview
* Blackbox Probes

Dashboards en:
`platforms/monitoring/grafana/provisioning/dashboards/`

---

# **3. Estructura del proyecto**

```
/opt/platforms/
├─ dhcp/
│   ├─ kea-dhcp4.json
│   └─ leases/
├─ dns/
│   ├─ Corefile
│   └─ zones/home.arpa
├─ proxy/
│   ├─ config/default.conf
│   └─ certs/
│       ├─ ca.crt
│       ├─ ca.key
│       ├─ www.grannycloud.com.crt
│       ├─ www.grannycloud.com.key
│       ├─ www.mesa-ami.com.crt
│       ├─ www.mesa-ami.com.key
│       ├─ www.sync-mesa-ami.com.crt
│       └─ www.sync-mesa-ami.com.key
├─ web/
│   └─ site/index.html
├─ monitoring/
│   ├─ prometheus/prometheus.yml
│   ├─ grafana/provisioning/dashboards/*.json
│   ├─ blackbox/blackbox.yml
├─ compose/
│   └─ docker-compose.yml
└─ README.md
```

---

# **4. Despliegue**

## 4.1 Clonar o copiar el proyecto

En la Raspberry:

```bash
sudo mkdir -p /platforms
sudo chown -R $USER:$USER /platforms
```

Copia los archivos del proyecto aquí o clona el repo.

---

## 4.2 Instalar Docker + Compose

```bash
sudo apt update
sudo apt install -y docker-ce docker-compose-plugin
sudo usermod -aG docker $USER
```

Salir y volver a entrar.

---

## 4.3 Levantar el proyecto

```bash
cd /platforms/compose
docker compose up -d
```

Verificar:

```bash
docker compose ps
```

---

# **5. Pruebas**

## 5.1 DHCP

En un cliente:

```
ipconfig /release
ipconfig /renew
```

Verificar:

* IP entre 100–200
* DNS = 192.168.1.2
* Gateway = 192.168.1.1

---

## 5.2 DNS

```
nslookup www.grannycloud.com
```

---

## 5.3 HTTPS

Abrir en navegador:

* [https://www.grannycloud.com](https://www.grannycloud.com)
* [https://www.mesa-ami.com](https://www.mesa-ami.com)
* [https://www.sync-mesa-ami.com](https://www.sync-mesa-ami.com)

⚠ Requiere instalar la CA en el dispositivo.

---

## 5.4 Prometheus

Visitar:

```
http://192.168.1.2:9090
```

Consultar:

```
up
node_memory_MemTotal_bytes
probe_success
```

---

## 5.5 Grafana

```
http://192.168.1.2:3000
```

* Usuario: `admin`
* Contraseña: `admin`

Ver dashboards importados correctamente.

---

# **6. Explicación técnica breve**

* **DHCP Kea** centraliza direccionamiento y garantiza que toda la red use tu DNS, NTP y dominio interno.
* **CoreDNS** actúa como DNS interno autoritativo para `home.arpa` y como forwarder para consultas externas.
* **Nginx reverse proxy + CA interna** permiten HTTPS real sin depender de Internet.
* **Prometheus** colecta métricas.
* **Exporters** entregan datos del host, contenedores y checks de red.
* **Grafana** visualiza todo con dashboards profesionales.
* **chrony** mantiene la hora del host → todos los contenedores la heredan.

---

# **7. Objetivo académico**

Este proyecto demuestra dominio de:

* Redes LAN
* Infraestructura como servicio
* Virtualización ligera (Docker)
* DNS, DHCP, TLS interno
* Servicios de monitoreo
* Reverse proxy seguro
* Automatización de despliegue

