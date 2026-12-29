<p align="center">
  <a href="https://sysadmindesks.com"><img src="img/banner-es.webp" alt="SysAdmin Desks: aprende soporte IT arreglando cosas. 193 tickets, 11 puestos, gratis en el navegador" width="100%"></a>
</p>

<h1 align="center">SysAdmin Desks</h1>

<p align="center">
  <b>El simulador gratuito de soporte IT donde arreglas el ticket, demuestras que funciona y lo documentas.</b>
</p>

<p align="center">
  <a href="https://sysadmindesks.com/?lang=es#/desk/ad-lockout"><img src="https://img.shields.io/badge/▶_Juega_el_primer_ticket-sin_cuenta-43c08f?style=flat-square&labelColor=0e1714" alt="Juega el primer ticket, sin cuenta"></a>
  <a href="https://sysadmindesks.com/tickets/?lang=es"><img src="https://img.shields.io/badge/tickets-193-43c08f?style=flat-square&labelColor=0e1714" alt="193 tickets"></a>
  <img src="https://img.shields.io/badge/precio-gratis-43c08f?style=flat-square&labelColor=0e1714" alt="Gratis">
  <img src="https://img.shields.io/badge/idiomas-EN_·_ES-43c08f?style=flat-square&labelColor=0e1714" alt="Inglés y español">
  <img src="https://img.shields.io/badge/instalación-ninguna-43c08f?style=flat-square&labelColor=0e1714" alt="Nada que instalar">
</p>

<p align="center">
  <a href="https://sysadmindesks.com/?lang=es"><b>Web</b></a> ·
  <a href="https://sysadmindesks.com/tickets/?lang=es"><b>Todos los tickets</b></a> ·
  <a href="https://sysadmindesks.com/help?lang=es"><b>Ayuda</b></a> ·
  <a href="https://sysadmindesks.com/equipos?lang=es"><b>Para equipos</b></a> ·
  <a href="README.md"><b>English</b></a>
</p>

---

Los cursos explican la teoría. El trabajo es un usuario que no puede trabajar, un reloj que corre y un arreglo que parece bueno y no lo es. **SysAdmin Desks te sienta en ese puesto**, en una empresa ficticia llamada Contoso, donde no hay nada real que romper.

<p align="center">
  <img src="img/demo-es.gif" alt="Un ticket en marcha: se desbloquea la cuenta y vuelve a bloquearse un minuto después" width="900">
</p>
<p align="center"><sub>Lo evidente es desbloquear la cuenta. Un minuto después vuelve a estar bloqueada. Ahora averigua por qué.</sub></p>

## Cómo funciona un ticket

```mermaid
flowchart LR
  A["Lo coges<br/>empieza el SLA"] --> B["Investigas<br/>consola, directorio, usuario"]
  B --> C["Arreglas la causa<br/>no el síntoma"]
  C --> D["Compruebas<br/>que funciona"]
  D --> E["Lo cierras con<br/>una nota de trabajo"]
  E --> F["Recibes tu nota<br/>y los motivos"]
  C -. "arreglo tentador" .-> B
```

- **Se corrige por el sistema, no por una plantilla.** El simulador mira cómo has dejado el equipo. Tapar el síntoma no basta.
- **Un SLA de verdad.** 20 minutos para un P1, 30 para un P2 y 45 para un P3, y solo se pausa con un motivo.
- **Personas, no solo máquinas.** Preguntas a quien abrió el ticket y escribes la nota que va a leer, con palabras que entienda.

## Por dentro

<table>
<tr><td width="50%" valign="top"><img src="img/queue-es.webp" alt="La cola de tickets"><br><b>La cola de tickets</b><br>Prioridad, SLA, estado y responsable, como en una mesa real.</td><td width="50%" valign="top"><img src="img/user-desk-es.webp" alt="El PC del usuario"><br><b>El PC del usuario</b><br>Te sientas en su puesto y ves lo que ve.</td></tr>
<tr><td width="50%" valign="top"><img src="img/network-room-es.webp" alt="La sala de red"><br><b>La sala de red</b><br>Racks, switches y firewalls con su línea de comandos.</td><td width="50%" valign="top"><img src="img/office-map-es.webp" alt="El mapa de oficinas"><br><b>El mapa de oficinas</b><br>Cada sede, planta a planta, con la gente que abre los tickets.</td></tr>
<tr><td width="50%" valign="top"><img src="img/career-es.webp" alt="Tu carrera"><br><b>Tu carrera</b><br>Puntos, estrellas e insignias, de becario/a a CIO.</td><td width="50%" valign="top"><img src="img/catalogue-es.webp" alt="El catálogo"><br><b>El catálogo</b><br>Busca por error, producto o síntoma.</td></tr>
</table>

## De becario/a a CIO

193 tickets en once puestos. Desde arquitectura no hay consola: tienes un expediente, preguntas a los implicados, eliges entre opciones con su coste y su riesgo, y defiendes tu decisión por escrito.

| Nivel | Puesto | Tickets | Prueba este |
|:---:|---|:---:|---|
| 0 | **Becario/a de soporte** | 6 | [Lunes: el puesto de la nueva incorporación no está listo](https://sysadmindesks.com/tickets/starter-desk-ready?lang=es) |
| 1 | **Técnico/a de soporte N1** | 14 | [La cola de la impresora de recepción que no se vacía](https://sysadmindesks.com/tickets/print-queue?lang=es) |
| 2 | **Técnico/a N1 sénior / N2** | 21 | [De viaje y sin acceso a Microsoft 365](https://sysadmindesks.com/tickets/ca-blocked?lang=es) |
| 3 | **N2 / Administrador/a junior** | 40 | [Planta 3: los portátiles nuevos no cogen IP](https://sysadmindesks.com/tickets/dhcp-scope-full?lang=es) |
| 4 | **Administrador/a de sistemas** | 51 | [Host ESXi «not responding» en vCenter](https://sysadmindesks.com/tickets/esxi-not-responding?lang=es) |
| 5 | **Ingeniero/a infra / Cloud** | 25 | [La factura de Azure se ha disparado este mes](https://sysadmindesks.com/tickets/azure-bill-spike?lang=es) |
| 6 | **Ingeniero/a DevOps / SRE** | 7 | [Pod en CrashLoopBackOff tras el despliegue](https://sysadmindesks.com/tickets/k8s-crashloop?lang=es) |
| 7 | **Arquitecto/a** | 11 | [ERP con RTO 4 h y RPO 15 min: diseña la recuperación](https://sysadmindesks.com/tickets/dr-erp-rto?lang=es) |
| 8 | **Responsable de IT** | 7 | [Cae el correo: lideras el incidente grave](https://sysadmindesks.com/tickets/major-incident-mail?lang=es) |
| 9 | **Director/a de IT** | 6 | [Recorte del 15 % en el presupuesto de IT](https://sysadmindesks.com/tickets/budget-cut-15?lang=es) |
| 10 | **CIO** | 5 | [Ransomware en una sede: decisión y comunicación al consejo](https://sysadmindesks.com/tickets/ransomware-board?lang=es) |

## Qué puedes practicar

| Tecnología | Incluye | Tickets |
|---|---|:---:|
| [Active Directory](https://sysadmindesks.com/tickets/active-directory?lang=es) | Bloqueos, replicación, Kerberos, Entra Connect | 10 |
| [Windows y Windows Server](https://sysadmindesks.com/tickets/windows-server?lang=es) | DNS, DHCP, GPO, NTFS, IIS, PowerShell | 30 |
| [Microsoft 365 y Entra ID](https://sysadmindesks.com/tickets/microsoft-365?lang=es) | Exchange Online, Teams, acceso condicional, SSO, PIM | 18 |
| [Intune y seguridad del puesto](https://sysadmindesks.com/tickets/intune-endpoint?lang=es) | BitLocker, MECM, Jamf, EPM, Android e iPhone, Defender | 14 |
| [Linux y DevOps](https://sysadmindesks.com/tickets/linux-devops?lang=es) | RHEL, Ubuntu, Nginx, Docker, Kubernetes, Terraform, Ansible | 24 |
| [Virtualización, copias y bases de datos](https://sysadmindesks.com/tickets/virtualisation-backup-databases?lang=es) | VMware, Hyper-V, Citrix, Veeam, SQL Server, MySQL | 18 |
| [Redes y monitorización](https://sysadmindesks.com/tickets/networking?lang=es) | Cisco, Aruba, FortiGate, pfSense, MikroTik, Zabbix, Grafana | 33 |
| [Hardware, servidores y RMA](https://sysadmindesks.com/tickets/hardware-servers?lang=es) | iDRAC, SAI, cintas, RMA, recepción de equipos | 17 |
| [Arquitectura y casos de decisión](https://sysadmindesks.com/tickets/architecture?lang=es) | DR, alta disponibilidad, nube o local | 11 |
| [Gestión de IT y servicio](https://sysadmindesks.com/tickets/management?lang=es) | SLA, contratos, incidentes graves, cambios | 7 |
| [Dirección de IT y CIO](https://sysadmindesks.com/tickets/leadership?lang=es) | Presupuesto, ISO 27001, ERP, ransomware ante el consejo | 11 |

Consolas: PowerShell y cmd, Bash, Cisco IOS, HP ProCurve, MikroTik RouterOS, Dell racadm e IBM i.

## Preguntas

<details>
<summary><b>¿De verdad es gratis?</b></summary>
<br>

Sí. El primer ticket no pide cuenta; para los demás hace falta una gratuita, con email o Google. No hay planes de pago ni publicidad.
</details>

<details>
<summary><b>¿Tengo que instalar algo o montar un laboratorio?</b></summary>
<br>

No. Funciona en el navegador, en ordenador, tableta o móvil. Los equipos, las personas y los datos son simulados.
</details>

<details>
<summary><b>¿Cuenta como experiencia laboral?</b></summary>
<br>

No, y lo decimos claro. Es práctica: un sitio seguro donde equivocarte antes de que haya un usuario esperando.
</details>

<details>
<summary><b>¿Puede usarlo mi equipo?</b></summary>
<br>

Sí. Hay tickets a medida y un itinerario de incorporación por puesto, con precio según el caso. Mira [SysAdmin Desks para equipos](https://sysadmindesks.com/equipos?lang=es).
</details>

<details>
<summary><b>¿Dónde está el código?</b></summary>
<br>

Es privado. Este repositorio solo presenta el proyecto.
</details>

## Vídeos y redes

Muchos tickets también están en vídeo: primero el problema y después la solución, para que lo intentes antes de verlo.

[YouTube (English)](https://www.youtube.com/@sysadmindesks_en) · [YouTube (Español)](https://www.youtube.com/@sysadmindesks) · [TikTok](https://www.tiktok.com/@sysadmindesks) · [LinkedIn](https://www.linkedin.com/in/igonzalez93)

---

<p align="center">
  <b>Tu primer ticket te espera: una cuenta que se bloquea cada mañana.</b><br><br>
  <a href="https://sysadmindesks.com/?lang=es#/desk/ad-lockout"><img src="https://img.shields.io/badge/Empezar_ahora-sysadmindesks.com-43c08f?style=for-the-badge&labelColor=0e1714" alt="Empezar ahora en sysadmindesks.com"></a>
</p>

<p align="center"><sub>© 2026 Iñigo González García. Todos los derechos reservados. <a href="https://sysadmindesks.com/legal?lang=es">Aviso legal</a> · <a href="https://sysadmindesks.com/privacy?lang=es">Privacidad</a></sub></p>
<p align="center"><sub>Contoso, sus personas y sus datos son ficticios. Proyecto independiente: los nombres de productos pertenecen a sus dueños.</sub></p>
