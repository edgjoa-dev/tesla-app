This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Trabajar con Docker (entorno CI/CD)

El `docker-compose.yml` levanta la infraestructura de calidad del proyecto. **No incluye un contenedor para la aplicación Next.js**: la app se ejecuta con `npm run dev` en local o se construye desde el pipeline de Jenkins.

### Requisitos

- Docker Engine y Docker Compose v2 (`docker compose ...`).

### Servicios

| Servicio | Imagen / build | Puertos | Propósito |
| --- | --- | --- | --- |
| `jenkins` | `./jenkins/Dockerfile` (basada en `jenkins/jenkins:lts-jdk17`, con Node 22 y plugins de Git, SonarQube, NodeJS, BlueOcean y credential binding) | `8081:8080`, `50000:50000` | Servidor de CI. Jenkins escucha en `http://localhost:8081`. |
| `sonarqube` | `sonarqube:community` | `9000:9000` | Análisis de calidad en `http://localhost:9000`. |
| `sonar_db` | `postgres:16` | Sin puertos expuestos | Base de datos de SonarQube, accesible solo dentro de la red `cicd`. |

Los datos se conservan en los volúmenes `jenkins_home`, `sonarqube_data`, `sonarqube_extensions`, `sonarqube_logs` y `sonar_db_data`.

### Comandos habituales

```bash
# Arrancar todos los servicios (reconstruye la imagen de Jenkins)
docker compose up -d --build

# Ver el estado de los contenedores
docker compose ps

# Seguir los logs de un servicio
docker compose logs -f jenkins
docker compose logs -f sonarqube

# Detener los servicios sin borrar datos
docker compose down

# Borrar TAMBIÉN los volúmenes (jenkins_home, SonarQube y Postgres)
docker compose down -v
```

### Primer arranque

1. Esperar a que Jenkins termine de inicializarse y obtener la contraseña temporal:

   ```bash
   docker compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
   ```

2. Entrar en `http://localhost:8081`, completar la configuración inicial e instalar el pipeline desde el `Jenkinsfile` del repositorio.

3. En `http://localhost:9000`, entrar con `admin`/`admin` y cambiar la contraseña. Generar un token en *My Account → Security → Tokens*.

4. En Jenkins, configurar:
   - La credencial de texto `sonar-token` con el token anterior (es la que espera el `Jenkinsfile`).
   - El servidor SonarQube con nombre `sonarqube` y URL `http://sonarqube:9000`, ya que Jenkins y Sonar comparten la red `cicd`.

5. Las credenciales de Postgres y SonarQube del `docker-compose.yml` (`sonar` / `sonar_pass`) son solo para desarrollo local: cámbialas antes de usar este entorno fuera de la máquina.

### Relación con el pipeline

El `Jenkinsfile` ejecuta: Checkout → `npm i` → `npm run lint` → `npm run build`. Las etapas de pruebas con cobertura y de análisis SonarQube están comentadas; sin embargo, la etapa `Quality Gate` (`waitForQualityGate`) permanece activa, por lo que el pipeline puede fallar hasta que se reactive el análisis y se configure su webhook.

`sonar-project.properties` espera el informe de cobertura en `coverage/lcov.info`, que se genera con `npm run test:coverage`.

> Nota: el proyecto usa npm (`package-lock.json`), aunque la imagen de Jenkins instala `pnpm`. El pipeline ejecuta `npm i`, por lo que debe mantenerse npm para no mezclar gestores de paquetes.

## Flujo de ramas e Integración Continua

### Estrategia de ramas

- `main`: rama principal de producción. Solo recibe los cambios desde `develop`.
- `develop`: rama de integración. **Todo Pull Request debe tener `develop` como destino**.
- `feature/***`: rama de trabajo de cada desarrollador para nuevas funcionalidades. Se crea desde `develop` y se elimina automáticamente tras fusionar el PR.
- `fix/***`: rama para corregir bugs. Se crea desde `develop`, se fusiona en `develop` y también se elimina automáticamente tras el PR.

### Workflow de GitHub Actions

`.github/workflows/ci.yml` se ejecuta en cada `pull_request` hacia `develop` (apertura, nuevos commits, reapertura y cambio de draft a ready). Solo procesa PRs cuyo prefijo de rama origen sea `feature/` o `fix/`, y que no estén en borrador.

El job `ci` instala dependencias con `npm ci` y ejecuta, en orden:

1. `npm run lint`
2. `npx tsc --noEmit`
3. `npm run test:coverage`
4. `npm run build`

Si todo pasa, el job `auto-merge` llama a `gh pr merge --auto --squash --delete-branch`. El PR queda marcado para fusionarse por squash en cuanto se cumplan las protecciones de `develop`, y su rama `feature/***` o `fix/***` se elimina al fusionarse. Los PRs desde forks no se fusionan automáticamente.

### Configuración del repositorio (una sola vez, por un administrador)

Estas opciones viven en GitHub y no se versionan en el repositorio:

1. **Settings → General → Pull Requests**: activar **Allow auto-merge** y **Automatically delete head branches**.
2. **Settings → Rules/Rulesets → develop**: exigir Pull Request y exigir que el check `Calidad` (job `ci` del workflow `CI`) esté en verde antes de fusionar; bloquear force-push y borrado de la rama.
3. Opcionalmente, proteger `main` para aceptar cambios solo desde `develop`.

Con esto, un desarrollador solo necesita abrir su PR de `feature/***` o `fix/***` a `develop`: el workflow valida el código y, si todo está correcto, el PR se fusiona y la rama se borra sin intervención manual.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
