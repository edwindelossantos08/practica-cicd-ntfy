# Práctica: CI/CD con GitHub Actions y ntfy.sh

Práctica de integración continua que envía una notificación al canal
`ntfy.sh/devops-itla` cada vez que se sube código a la rama `main`.

**Valor:** 5 pts

## Contenido

- `hola.js` — Programa "Hola Mundo" en JavaScript.
- `.github/workflows/alerta.yml` — Workflow de GitHub Actions que:
  1. Clona el repositorio.
  2. Configura Node.js 20.
  3. Ejecuta `hola.js`.
  4. Envía una notificación a `ntfy.sh/devops-itla` con datos del commit.

## Cómo probar localmente

```bash
node hola.js
```

## Cómo probar la integración continua

1. Sube el repositorio a GitHub.
2. Suscríbete al canal en tu teléfono o navegador:
   <https://ntfy.sh/devops-itla>
3. Haz un commit y push a la rama `main`.
4. Recibirás la notificación cuando el workflow termine.

## Cómo suscribirse a ntfy.sh/devops-itla

- **Navegador:** abrir <https://ntfy.sh/devops-itla>.
- **Móvil:** instalar la app *ntfy* (Android/iOS) y suscribirse al
  topic `devops-itla`.
- **CLI:** `curl -s ntfy.sh/devops-itla/json`
