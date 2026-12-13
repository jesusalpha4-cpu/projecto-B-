# ASCENSOS BELIVERS

Prototipo web inicial para administrar equipos, puntuaciones, ranking y jornadas.

## Probar localmente
Abre `index.html` en un navegador. No necesita instalar dependencias.

## Publicar con GitHub Pages
1. Crea un repositorio nuevo en GitHub, por ejemplo `ascensos-belivers`.
2. Sube `index.html` y este README.
3. En el repositorio entra a **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona `main` y `/ (root)` y guarda.
6. GitHub te dará la dirección pública del sitio.

## Acceso de demostración
Entra a Administrador y usa la clave `BELIVERS2026`.

## IMPORTANTE: antes de usarlo oficialmente
Este primer prototipo guarda datos en el almacenamiento local del navegador. Eso significa que los cambios no se comparten entre dispositivos ni usuarios. La clave de demostración está en el código y NO es seguridad real. No publiques información privada ni uses esta clave como acceso administrativo real.

Para convertirlo en una plataforma oficial multiusuario, el siguiente paso es conectar una base de datos y autenticación (por ejemplo Supabase), con permisos para que solamente administradores autorizados puedan modificar puntos, equipos y jornadas.
