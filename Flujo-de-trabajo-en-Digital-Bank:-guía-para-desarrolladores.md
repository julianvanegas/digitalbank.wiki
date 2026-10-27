# Flujo de trabajo en DigitalBank

Esta guía resume el flujo de desarrollo, revisión y promoción de cambios en DigitalBank. El objetivo es mantener trazabilidad, calidad y estabilidad en cada entorno.

## 1. Ramas y entornos

Las ramas principales están protegidas: no se permite hacer *push* directo. Todo cambio debe ingresar mediante un Pull Request (PR).

| Rama | Propósito | Origen de los cambios |
| --- | --- | --- |
| `develop` | Integración del desarrollo | Funcionalidades y tareas terminadas |
| `quality` | Pruebas de calidad (QA) | Cambios promovidos desde `develop` y correcciones de QA |
| `main` | Producción | Versiones aprobadas desde `quality` |

Las ramas de trabajo deben usar uno de estos prefijos:

| Prefijo | Uso | Rama base y destino habitual |
| --- | --- | --- |
| `feature/` | Nueva funcionalidad | `develop` |
| `bugfix/` | Corrección de un error | `develop` |
| `task/` | Tarea técnica, de infraestructura o documentación | `develop` |
| `hotfix/` | Corrección urgente detectada en QA o producción | `quality` |
| `work/` | Trabajo exploratorio o en curso | PR manual |

## 2. Requisitos antes de comenzar

Consulta los requisitos y la configuración local en el [`README.md`](https://github.com/julianvanegas/digitalbank/blob/main/README.md). En particular:

- Usa JDK 21 y PostgreSQL.
- Configura las variables definidas en `.env.example`.
- No subas `.env`, credenciales, contraseñas ni datos personales reales.

## 3. Crear una rama de trabajo

### Desarrollo de una funcionalidad o tarea

Parte siempre de `develop` actualizado:

```shell
git switch develop
git pull --ff-only origin develop
git switch -c prefijo/nombre-descriptivo
```

Puedes sustituir `prefijo` por `feature/`, `task/` o `bugfix/` según corresponda.

### Corrección en QA

Para una corrección identificada en `quality`, parte de esa rama:

```shell
git switch quality
git pull --ff-only origin quality
git switch -c hotfix/nombre-descriptivo
```

## 4. Desarrollar y validar localmente

Realiza cambios pequeños y relacionados. Antes de subir la rama:

1. Añade pruebas automatizadas para todo cambio de comportamiento.
2. Si corriges un error, incluye una prueba que falle sin la corrección.
3. Si modificas el esquema de base de datos, crea una nueva migración Flyway (`V<n>__descripcion.sql`); no edites migraciones ya aplicadas.
4. Ejecuta la validación completa:

   ```shell
   ./mvnw verify
   ```

La cobertura mínima de líneas es del 65%. El CI también ejecuta el análisis de SonarCloud en cada PR.

## 5. Registrar y subir los cambios

Usa commits pequeños, con mensajes breves en español, en modo imperativo. Se recomienda seguir Conventional Commits:

```shell
git add .
git commit -m "Agrega validación de transferencias"
git push -u origin prefijo/nombre-descriptivo
```

## 6. Creación y revisión del Pull Request

El workflow de automatización crea un PR al hacer *push* de estas ramas:

- `feature/*`, `bugfix/*` y `task/*` hacia `develop`.
- `hotfix/*` hacia `quality`.

Para otros casos se debe creae el PR manualmente desde GitHub.

Al crear o completar el PR:

1. Usa la [plantilla de Pull Request](https://github.com/julianvanegas/digitalbank/blob/main/.github/pull_request_template.md).
2. Describe qué cambia y por qué.
3. Relaciona el Work Item o issue correspondiente.
4. Completa el checklist de calidad.
5. Indica los comandos de validación ejecutados y sus resultados.
6. Espera que el CI termine correctamente y que las revisiones requeridas estén aprobadas.

Los revisores se asignan según [`CODEOWNERS`](https://github.com/julianvanegas/digitalbank/blob/main/.github/CODEOWNERS). Responde a los comentarios con nuevos commits en la misma rama; no cierres ni recrees el PR para incorporar cambios.

## 7. Promoción entre entornos

Los PR hacia las ramas superiores se crean manualmente:

1. **Desarrollo a QA:** `develop` hacia `quality`.
2. **Correcciones de QA:** `quality` hacia `develop`, para devolver a desarrollo los parches aplicados durante las pruebas.
3. **QA a producción:** `quality` hacia `main`, después de la aprobación de QA.

La imagen del contenedor se publica en GitHub Container Registry (GHCR) cuando se fusiona un PR de `quality` hacia `main` o cuando se publica un release. El despliegue de producción se ejecuta con el release publicado.

## 8. Resolver conflictos de fusión

Un conflicto ocurre cuando Git no puede combinar automáticamente los cambios, normalmente porque dos ramas modificaron las mismas líneas.

Actualiza tu rama con la base del PR:

```shell
git fetch origin
git merge origin/develop
```

Si el PR apunta a `quality`, usa `git merge origin/quality` en su lugar.

Después:

1. Revisa cada archivo en conflicto y conserva la intención correcta de ambos cambios.
2. Elimina los marcadores `<<<<<<<`, `=======` y `>>>>>>>`.
3. Marca los archivos resueltos y crea un commit:

   ```shell
   git add archivo-en-conflicto
   git commit -m "Resuelve conflictos con develop"
   ```

4. Ejecuta nuevamente `./mvnw verify`.
5. Sube la rama para actualizar el PR:

   ```shell
   git push
   ```

## 9. Estándares y documentación

- Usa DTO para la entrada y salida de los controladores; no expongas entidades JPA.
- Respeta la estructura de módulos y las reglas de dependencia documentadas en los [ADR](https://github.com/julianvanegas/digitalbank/tree/main/docs/adr).
- Valida entradas con Bean Validation y utiliza `BusinessException` para errores de negocio.
- Documenta decisiones arquitectónicas significativas mediante un nuevo ADR; los ADR existentes son inmutables.
- Actualiza la documentación relacionada cuando cambie el comportamiento del sistema.
- Para reportar vulnerabilidades, sigue la [política de seguridad](https://github.com/julianvanegas/digitalbank/blob/main/SECURITY.md); no las publiques en issues ni PR públicos.