# Security Policy

## Reportar un problema

No abras un issue público con:

- contraseñas de Selkies,
- URLs `*.trycloudflare.com` activas,
- tokens de Cloudflare TURN,
- claves de API de Kaggle,
- logs que contengan cualquiera de los anteriores.

Si necesitas reportar algo sensible, usa el canal privado del repositorio
(Security Advisories de GitHub) o contacta al mantenedor por un medio privado.

## Alcance

Este es un proyecto **experimental**. Por diseño:

- El usuario `AlienOS` tiene `sudo` sin contraseña.
- El escritorio se publica mediante un Quick Tunnel público.
- La autenticación es básica (usuario/contraseña).
- La sesión de Kaggle es efímera y no está pensada para datos sensibles.

No se considera una vulnerabilidad que el escritorio tenga root si alguien
conoce la URL y la contraseña: es el comportamiento esperado. Tampoco se
considera una vulnerabilidad la falta de persistencia o el cierre de la sesión
por parte de Kaggle.

## Recomendaciones

- No reutilices contraseñas reales.
- No publiques capturas con la URL o la contraseña visibles.
- Borra los outputs del notebook antes de hacer commit.
- Si expones el proyecto, considera desactivar `NOPASSWD` y el túnel público.
