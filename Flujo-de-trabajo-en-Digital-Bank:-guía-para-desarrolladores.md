Esta guía establece el estándar de trabajo del equipo para garantizar la calidad del código, el correcto uso de los entornos y la revisión colaborativa mediante Pull Requests (PR).

## 1. Arquitectura y protección de ramas.

* **Ramas principales:** El repositorio se organiza mediante las ramas `develop`, `quality` y `main`.

* **Protección estricta:** A través de reglas de protección de ramas, nadie tiene permitido subir código directamente (*push*) a estas ramas principales. Todo cambio que intente entrar a ellas debe hacerse obligatoriamente a través de un Pull Request (PR).

* **Ramas de trabajo (Work Branches):** Cualquier nueva funcionalidad debe desarrollarse en una rama de trabajo que sale de `develop` y vuelve a `develop`. Y cualquier nueva corrección deben realizarse en una rama de trabajo que sale de `quality` y vuelve a `quality`.

* **Nomenclatura:** Las ramas de trabajo deben utilizar obligatoriamente uno de los siguientes prefijos para que las automatizaciones las detecten: `feature/*`, `work/*`, `bugfix/*`, `hotfix/*` o `task/*`.


## 2. Paso a paso para desarrollar una tarea

1. **Ubicar la rama de partida:** Iniciar en `develop` para desarrollo o `quality` para pruebas.
```shell
git checkout nombre-de-la-rama-de-partida
```

2. **Crear la rama:** A partir de `develop` o `quality` según sea el caso, crea tu rama local de trabajo.
```shell
git checkout -b prefijo/nombre-de-tu-rama-nueva
```
> <sup>Los prefijos pueden ser: `feature/`, `work/`, `bugfix/`, `hotfix/` o `task/`.</sup>

3. **Guardar cambios:** Trabaja en tu código y registra los cambios localmente ejecutando:
```shell
git add .
```

```shell
git commit -m "mensaje"
```

4. **Subir código:** Envía tu rama al repositorio remoto utilizando el comando:
```shell
git push origin prefijo/nombre-de-tu-rama
```


## 3. Automatizaciones desde ramas de trabajo hacia `develop`.

El paso de tu rama de trabajo local hacia el entorno de desarrollo cuenta con integraciones de GitHub Actions:

* **Autocreación de PR:** Al hacer *push* a GitHub, una Acción detectará el prefijo de tu rama y creará de forma automática el Pull Request apuntando hacia `develop`.

* **Plantilla y descripción:** El PR se autocompletará con el contenido plantilla definida. Como desarrollador, solo debes ingresar al enlace generado para editar el texto de la plantilla y marcar los checkboxes requeridos.

* **Revisores del PR:** No es necesario asignar revisores manualmente; la automatización se encarga de asignar automáticamente a los desarrolladores que deben aprobar tus cambios.

* **Aprobación del PR:** Una vez que tu Pull Request sea aprobado, se integrará automáticamente en la rama develop. Para reflejar estos cambios en tu entorno local, cambia a tu rama de trabajo y actualízala con el siguiente comando:
```shell
git pull
```


## 4. Flujo manual hacia ramas superiores `quality` y `main`.

Todo movimiento posterior a `develop` requiere la creación manual de Pull Requests desde la interfaz de GitHub:

* **Pase a QA:** Cuando el equipo decida que es momento de probar en el entorno de calidad, alguien deberá abrir un PR manualmente desde `develop` apuntando hacia `quality`.

* **Retorno hacia desarrollo:** Si durante la etapa de pruebas en `quality` se aplican parches o arreglos rápidos, o se aprueba la versión se debe abrir un PR de regreso desde `quality` hacia `develop` para asegurar que el entorno de desarrollo tenga esos parches.

* **Pase a producción:** Una vez que QA apruebe la versión, se debe abrir otro PR manual desde `quality` hacia `main` para pasar a producción.


## 5. Conflictos de fusión (Merge Conflicts).

* Un conflicto de fusión ocurre cuando Git no puede combinar dos versiones de un archivo automáticamente, lo cual pasa casi siempre porque dos personas editaron la misma línea de código o una editó un archivo que otra eliminó.

* En estos casos, Git pausa el proceso y te pide que decidas manualmente qué versión del código mantener.