# todo-list-aws-config

Este repositorio contiene únicamente la configuración asociada al despliegue SAM del proyecto `todo-list-aws`.

## Propósito

- Centralizar las configuraciones de `sam` (archivo `samconfig.toml`) para los entornos definidos (`staging` y `production`).
- Separación por ramas de la configuración de cada entorno.
- Permitir mantener configuraciones separadas del código fuente para facilitar pipelines y despliegues automáticos.

## Contenido

- `samconfig.toml`: archivo con las variables y parámetros reutilizables por `sam deploy --config-env <env>`.

## Uso

Descargar el fichero samconfig.toml desde la rama del entorno que se quiera lanzar.

* Para `staging`:

```bash
wget https://raw.githubusercontent.com/rubjmnz93/todo-list-aws-config/refs/heads/staging/samconfig.toml
```

* Para `production`:

```bash
wget https://raw.githubusercontent.com/rubjmnz93/todo-list-aws-config/refs/heads/production/samconfig.toml
```