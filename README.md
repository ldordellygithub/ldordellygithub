<div align="center">

# Luis Dordelly

### Cloud, Backend & QA Automation Engineer

Construyo sistemas mantenibles, APIs, pruebas automatizadas y soluciones cloud con Python, FastAPI, Docker, Terraform y AWS.

<p>
  <img src="https://img.shields.io/badge/AWS_Certified-CLF--C02-FF9900?style=for-the-badge" alt="AWS Certified Cloud Practitioner">
  <img src="https://img.shields.io/badge/AWS_Certified-AIF--C01-232F3E?style=for-the-badge" alt="AWS Certified AI Practitioner">
</p>

<p>
  <a href="https://github.com/ldordellygithub">
    <img src="https://img.shields.io/github/followers/ldordellygithub?label=Followers&style=for-the-badge&logo=github" alt="GitHub followers">
  </a>
  <a href="https://github.com/ldordellygithub?tab=repositories">
    <img src="https://img.shields.io/badge/Repositories-View-181717?style=for-the-badge&logo=github" alt="Repositories">
  </a>
  <a href="https://fx-forward-demo-workbench.streamlit.app/">
    <img src="https://img.shields.io/badge/Live_Demo-FX_Forward_QA-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live Demo">
  </a>
  <img src="https://komarev.com/ghpvc/?username=ldordellygithub&style=for-the-badge&color=0e75b6" alt="Profile views">
</p>

📍 Medellín, Colombia · Disponible para oportunidades Cloud, Backend y QA Automation

</div>

---

## Sobre mí

Ingeniero enfocado en **desarrollo Backend, arquitectura Cloud y aseguramiento de calidad automatizado (QA)**, aplicando Clean Architecture, documentación técnica (ADRs y diagramas) y código verificable en producción.

Actualmente trabajo en cuatro áreas principales:

- **Backend & Arquitectura:** APIs REST y servicios mantenibles con Python, FastAPI, Node.js, Spring Boot, PostgreSQL y Clean Architecture.
- **QA & Testing Automation:** pruebas automatizadas con Pytest y Streamlit AppTest, validación de reglas financieras, trazabilidad de requisitos y pipelines CI/CD.
- **Cloud & DevOps:** AWS (**CLF-C02** · **AIF-C01** · preparando **SAA-C03**), GCP, Docker, Terraform y GitHub Actions.
- **Data & AI Engineering:** procesamiento estructurado con Python/SQL y automatización aplicada con IA.

🎯 **Objetivo:** Consolidarme como **Senior Cloud & AI Engineer / Architect**, combinando ingeniería de software limpia, calidad automatizada y arquitecturas cloud escalables.

---

## Tecnologías

<div align="center">

### Languages

<img src="https://skillicons.dev/icons?i=python,ts,js,java,go,bash" alt="Python, TypeScript, JavaScript, Java, Go and Bash" />

### Backend & APIs

<img src="https://skillicons.dev/icons?i=fastapi,nodejs,express,flask,spring" alt="FastAPI, Node.js, Express, Flask and Spring Boot" />

### Cloud, DevOps & IaC

<img src="https://skillicons.dev/icons?i=aws,gcp,docker,kubernetes,terraform,githubactions,linux,git" alt="AWS, GCP, Docker, Kubernetes, Terraform, GitHub Actions, Linux and Git" />

### Databases 

<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,firebase" alt="PostgreSQL, MySQL, MongoDB, Firebase," />

### QA Automation, Testing & Architecture

<p>
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest" />
  <img src="https://img.shields.io/badge/Streamlit_AppTest-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit AppTest" />
  <img src="https://img.shields.io/badge/Ruff-261230?style=for-the-badge&logo=ruff&logoColor=D7FF64" alt="Ruff" />
  <img src="https://img.shields.io/badge/Mypy-2A6DB2?style=for-the-badge&logo=python&logoColor=white" alt="Mypy" />
  <img src="https://img.shields.io/badge/Clean_Architecture-0F172A?style=for-the-badge" alt="Clean Architecture" />
  <img src="https://img.shields.io/badge/Gitleaks_Security-16A34A?style=for-the-badge" alt="Gitleaks Security" />
</p>

</div>

---

## Proyectos destacados


### FX Forward QA Workbench

<a href="https://github.com/ldordellygithub/FX_Forward_QAWorkbench">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=ldordellygithub&repo=FX_Forward_QAWorkbench&theme=transparent&hide_border=true" alt="FX Forward QA Workbench">
</a>

Plataforma interactiva de **Quality Assurance Financiero** para validar operaciones FX Forward, detectar discrepancias contractuales, calcular cashflows con precisión decimal y gestionar defectos con trazabilidad.

**Tecnologías:** Python 3.11 · Streamlit · Pytest · Ruff · mypy · GitHub Actions · Clean Architecture.

**Capacidades principales:**

- Validación de reglas contractuales FX Forward (`BR-01` a `BR-10`).
- Cálculos financieros utilizando `Decimal`, sin errores de precisión por `float`.
- Detección automática de discrepancias y clasificación PASS / FAIL / INVALID.
- Gestión del ciclo de vida de defectos y retesting auditable.
- Historial de ejecuciones y persistencia JSON con escritura atómica.
- Arquitectura limpia, documentación técnica y desarrollo basado en especificaciones (SDD).

**Calidad de ingeniería:**
- 303 pruebas automatizadas aprobadas.
- 98 % de cobertura de código.
- 146/146 criterios de trazabilidad documentados.
- Integración continua con GitHub Actions.

🚀 **[Demo interactiva](https://fx-forward-demo-workbench.streamlit.app/)** · 📂 **[Código fuente](https://github.com/ldordellygithub/FX_Forward_QAWorkbench)** · 🏗️ **[Arquitectura](https://github.com/ldordellygithub/FX_Forward_QAWorkbench/tree/main/docs/architecture)**

<sub>Prototipo técnico independiente que utiliza exclusivamente datos sintéticos. No tiene conexión con Murex MX.3 ni sistemas bancarios reales.</sub>

---


### API REST con Node.js

<a href="https://github.com/ldordellygithub/ApiNevada_hom">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=ldordellygithub&repo=ApiNevada_hom&theme=transparent&hide_border=true" alt="ApiNevada_hom">
</a>

API REST organizada por capas utilizando `routes`, `controllers`, `services` y `models`.

**Tecnologías:** Node.js · Express · MongoDB · Mongoose · Docker

**Incluye:**

- Middleware global de errores
- Validación de entradas
- Separación por responsabilidades
- Configuración preparada para seguridad y observabilidad
- Estructura inicial de pruebas

---

## En desarrollo

- AWS Solutions Architect – Associate
- Infrastructure as Code con Terraform
- Kubernetes y container orchestration
- APIs tipadas con FastAPI
- Automated testing en pipelines CI/CD
- Observabilidad y logging
- Arquitectura de sistemas distribuidos
- Fundamentos de Data Engineering e AI

---

---

---

## Mi forma de trabajar

Construyo soluciones siguiendo un ciclo iterativo que combina análisis, desarrollo, calidad, automatización y mejora continua.

<table>
  <tr>
    <td align="center" width="14%">
      <h3>🔎</h3>
      <strong>Entender</strong><br>
      <sub>Analizo el problema, el contexto y las necesidades del usuario.</sub>
    </td>
    <td align="center" width="14%">
      <h3>🧭</h3>
      <strong>Diseñar</strong><br>
      <sub>Defino una solución simple, escalable y mantenible.</sub>
    </td>
    <td align="center" width="14%">
      <h3>⚙️</h3>
      <strong>Construir</strong><br>
      <sub>Implemento aplicando buenas prácticas y separación de responsabilidades.</sub>
    </td>
    <td align="center" width="14%">
      <h3>🧪</h3>
      <strong>Validar</strong><br>
      <sub>Pruebo el comportamiento y detecto errores lo antes posible.</sub>
    </td>
    <td align="center" width="14%">
      <h3>🚀</h3>
      <strong>Automatizar</strong><br>
      <sub>Integro CI/CD, Docker y procesos reproducibles.</sub>
    </td>
    <td align="center" width="14%">
      <h3>📊</h3>
      <strong>Observar</strong><br>
      <sub>Reviso logs, resultados y métricas para tomar mejores decisiones.</sub>
    </td>
    <td align="center" width="14%">
      <h3>🔁</h3>
      <strong>Mejorar</strong><br>
      <sub>Itero sobre la solución con base en la evidencia y el feedback.</sub>
    </td>
  </tr>
</table>
