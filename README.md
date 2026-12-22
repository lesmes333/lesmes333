<picture>
<source media="(max-width: 600px)" srcset="./assets/cabecera-movil.svg"/>
<img src="./assets/cabecera.svg" width="100%" alt="Luis Alberto Lesmes Hernández. Técnico en ciberseguridad: SIEM, respuesta a incidentes, DLP y auditoría."/>
</picture>

<p align="center">
<a href="https://www.linkedin.com/in/luis-alberto-lesmes-hern%C3%A1ndez-03207838b"><img src="./assets/boton-linkedin.svg" height="40" alt="Hablemos en LinkedIn"/></a>
&nbsp;
<a href="mailto:lesmes.luisber@gmail.com"><img src="./assets/boton-correo.svg" height="40" alt="Escríbeme a lesmes.luisber@gmail.com"/></a>
</p>

Soy técnico en el departamento de Ciberseguridad de **Zunder**. Detecto y resuelvo incidentes, protejo identidades, datos y nube, y busco los puntos débiles antes de que los encuentre otro.

Me gusta entender cómo se ataca algo para saber defenderlo, y automatizar todo lo que se repite.

## Qué hago

<table>
<tr>
<td width="50%" valign="top">

### SIEM y respuesta a incidentes

Vigilo alertas y logs, separo lo real del ruido, investigo qué ha pasado y llevo el incidente hasta el cierre. Después, la regla que lo detecta antes la próxima vez.

`Microsoft Sentinel` `Defender XDR` `KQL`

</td>
<td width="50%" valign="top">

### Identidad y accesos

Quién entra, desde dónde y con qué permisos. Acceso condicional, MFA, inicios de sesión de riesgo y equipos que cumplen antes de conectarse.

`Entra ID` `Intune` `Acceso condicional`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Protección de datos

Políticas para que la información sensible no salga por un USB, un correo, una sesión remota o la nube. Y revisión de los avisos que generan.

`Purview` `DLP`

</td>
<td width="50%" valign="top">

### Perímetro y WAF

Reglas de firewall y WAF, VPN, TLS y DNS. Lo que se publica en internet, publicado a propósito y protegido.

`Fortinet` `WAF` `Cloudflare` `Nginx`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Seguridad en Google Cloud

Hallazgos, permisos y logs. Corrección de configuraciones inseguras y automatización de lo repetitivo.

`GCP` `Security Command Center` `Python`

</td>
<td width="50%" valign="top">

### Campañas de phishing

Simulaciones completas: escenario, envío, medición y formación. También el análisis de los correos sospechosos que llegan de verdad.

`GoPhish` `SPF, DKIM y DMARC` `Concienciación`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Threat intelligence y OSINT

Qué activos están expuestos, qué credenciales se han filtrado y quién habla de la empresa en la dark web. Avisos de fabricantes e INCIBE-CERT traducidos a impacto real.

`Shodan` `SOCRadar` `VirusTotal` `MITRE ATT&CK`

</td>
<td width="50%" valign="top">

### Auditorías y vulnerabilidades

Aplicaciones web, API, nube, identidades, red e IA. Encuentro el fallo, lo demuestro, lo priorizo y compruebo que queda arreglado.

`OWASP` `Burp Suite` `Nmap` `CIS Benchmarks`

</td>
</tr>
</table>

## Cómo resuelvo un incidente

<picture>
<source media="(max-width: 600px)" srcset="./assets/incidente-movil.svg"/>
<img src="./assets/incidente.svg" width="100%" alt="Seis pasos: detectar con SIEM y Defender, clasificar si es real o ruido, investigar con KQL, IOC y logs, contener aislando y bloqueando, recuperar, y aprender con un informe y una regla nueva."/>
</picture>

## Qué capas defiendo

<picture>
<source media="(max-width: 600px)" srcset="./assets/capas-movil.svg"/>
<img src="./assets/capas.svg" width="100%" alt="Perímetro con Fortinet, WAF, Cloudflare y VPN. Identidad con Entra ID y MFA. Equipos y correo con Defender XDR e Intune. Nube con Google Cloud. Datos con Purview DLP. Todo vigilado desde el SIEM, Microsoft Sentinel."/>
</picture>

## Proyectos

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/lesmes333/OSINT-Prototype"><img src="./assets/osint.svg" width="100%" alt="De un dominio a sus activos, tecnologías, CVE e informe"/></a>

### [OSINT Recon Suite](https://github.com/lesmes333/OSINT-Prototype)

Le das un dominio y te dice qué tiene expuesto: subdominios, tecnologías, **CVE** con exploit público, avisos de **INCIBE-CERT** y filtraciones en la dark web. Solo con fuentes públicas y de forma pasiva. Hecho con Cristian.

`Python` `Threat intelligence` `Tor`

</td>
<td width="50%" valign="top">

<img src="./assets/phishing.svg" width="100%" alt="GoPhish en Docker sobre Google Cloud, detrás de Nginx, WAF y VPN, con correo autenticado"/>

### Simulación de phishing

Plataforma desplegada en un entorno real para campañas de concienciación: enseñar a reconocer un engaño antes de que llegue uno de verdad.

`GoPhish` `Google Cloud` `Nginx` `Fortinet`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="./assets/laboratorio.svg" width="100%" alt="Clúster Proxmox con máquinas Kali, Debian y Windows Server"/>

### Laboratorio personal

Mi sitio para romper cosas sin consecuencias. Entornos aislados donde practico el ataque y compruebo la defensa.

`Proxmox` `Kali` `Docker`

</td>
<td width="50%" valign="top">

<a href="https://github.com/lesmes333/orbita"><img src="./assets/orbita.svg" width="100%" alt="Tus cuentas de Instagram en tres anillos: mutuos, te siguen y no te siguen"/></a>

### [Órbita](https://github.com/lesmes333/orbita)

Descubre quién no te sigue en Instagram y quién te ha dejado de seguir. Un solo archivo, sin instalar nada, sin pedirte la contraseña y sin que tus datos salgan del navegador.

`JavaScript` `IndexedDB` `Sin dependencias`

</td>
</tr>
</table>

## Herramientas

<p align="center">
<img src="https://skillicons.dev/icons?i=linux,debian,kali,bash,powershell,python,docker,nginx,gcp,azure,aws,cloudflare,mysql,git,php,js&perline=8" alt="Linux, Debian, Kali, Bash, PowerShell, Python, Docker, Nginx, Google Cloud, Azure, AWS, Cloudflare, MySQL, Git, PHP y JavaScript"/>
</p>

<details>
<summary><b>Ver todas las herramientas y metodologías</b></summary>
<br>

**Microsoft:** Sentinel, Defender for Endpoint, Office 365, Identity y Cloud Apps, Intune, Entra ID, Purview DLP, KQL.

**Nube, red y perímetro:** Google Cloud, Cloud Logging, Cloud Monitoring, Security Command Center, AWS Route 53, Cloudflare WAF, Fortinet, pfSense, Proxmox VE, Active Directory, Let's Encrypt, OpenSSL.

**Auditoría:** Burp Suite, OWASP ZAP, Metasploit, Nmap, Wireshark, sqlmap, ffuf, Gobuster, Hydra, Hashcat, John the Ripper, GoPhish, Postman.

**OSINT y threat intelligence:** Shodan, Censys, Netlas, VirusTotal, urlscan.io, SOCRadar, Hudson Rock, BeVigil, Tor, INCIBE-CERT.

**Metodologías:** MITRE ATT&CK, OWASP Top 10, API Security Top 10, Top 10 for LLM, WSTG, CIS Benchmarks.

</details>

## Certificaciones en curso

<picture>
<source media="(max-width: 600px)" srcset="./assets/certificaciones-movil.svg"/>
<img src="./assets/certificaciones.svg" width="100%" alt="Certificaciones en curso: HTB CWES de Hack The Box, eJPTv2 de INE Security y Associate Cloud Engineer de Google Cloud"/>
</picture>

1. **HTB CWES** (Certified Web Exploitation Specialist), de Hack The Box. Encontrar y explotar fallos en aplicaciones web y API, y documentarlos en un informe profesional.
2. **eJPTv2** (Junior Penetration Tester), de INE Security. Pentesting práctico de redes, sistemas y web, de la enumeración a la postexplotación.
3. **Associate Cloud Engineer**, de Google Cloud. Desplegar, operar y proteger entornos en la nube.

Además, sigo profundizando en **KQL** y Microsoft Sentinel, ingeniería de detección, análisis de malware y seguridad en **IA**.

## Mi recorrido

<picture>
<source media="(max-width: 600px)" srcset="./assets/recorrido-movil.svg"/>
<img src="./assets/recorrido.svg" width="100%" alt="SMR en Centro IMPLIKA de Valladolid, de 2020 a 2022. ASIR en el C.I.F.P. Camino de la Miranda de Palencia, de 2024 a 2026. Hoy, ciberseguridad en Zunder."/>
</picture>

<p align="center"><br>¿Tienes un proyecto de seguridad en mente? <a href="mailto:lesmes.luisber@gmail.com"><b>Escríbeme</b></a> o hablamos por <a href="https://www.linkedin.com/in/luis-alberto-lesmes-hern%C3%A1ndez-03207838b"><b>LinkedIn</b></a>.</p>
