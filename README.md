# Listas del Optimizador

Este repositorio solo contiene **datos**: las listas de bloqueo y los catálogos que usa la app Optimizador para
Android, preparados y **firmados** cada día de forma automática. No contiene la app ni su código.

La app los descarga (cada día, con Wi-Fi) y solo los usa si el manifiesto lleva su firma y cada archivo tiene el
tamaño y la huella SHA-256 que dice el manifiesto.

| Archivo | Qué es |
|---|---|
| `v1/manifiesto.json` | Versión (aaaammddhhmm, UTC) y, de cada archivo, su ruta, su tamaño y su SHA-256 (sin comprimir) |
| `v1/manifiesto.firma` | Firma ECDSA P-256 con SHA-256 del manifiesto, en base64 |
| `v1/listas/listas.bin.gz` | Los dominios de todas las listas de bloqueo, con la máscara de las listas en las que está cada uno |
| `v1/listas/listas.json.gz` | Los datos de cada lista (nombre, fecha, número de dominios) |
| `v1/datos/rastreadores.json.gz` | Las firmas de los SDK de rastreo |
| `v1/datos/stalkerware.json.gz` | Los indicadores de las apps espía y de vigilancia |
| `v1/datos/desinstalables.json.gz` | Las apps del sistema que se pueden quitar sin problemas |
| `v1/datos/malware.bin.gz` | Las firmas del antivirus: huellas de APK maliciosos, paquetes y certificados del software espía |
| `v1/datos/ipasn.bin.gz` | De qué red (sistema autónomo y empresa) y de qué país es cada rango de direcciones IP |
| `v1/fuentes/malware.txt.gz` | Los servidores de control del malware de Android, en texto (no lo usa la app: va en las listas) |

Clave pública de la firma (X.509, base64):

```
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEB6CNcR0WhHDEBwLV9xXcgXG+z20vBvs2+Uzx1KZkwEwewBbeBviYbU+YFp13Fbdzm+4J0gmjqTaRjqidJvKzWQ==
```

De dónde sale cada cosa y con qué licencia: [LICENCIAS.md](LICENCIAS.md).
