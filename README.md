# ASCENSOS BELIVERS — versión 2

Plataforma inicial para Free Fire: salas de entrenamiento, equipos, torneos y ranking.

## Configuración incluida
- Creación de salas: administrador y capitanes.
- Registro de equipos: cada capitán crea su cuenta y registra su equipo.
- Puntuación: kills + puntos por posición.
- Panel de administración: captura de resultados.
- Torneos: publicación por el administrador.

## Probar
Abre `index.html` en un navegador moderno.

### Cuenta de administrador de demostración
- Correo: `admin@belivers.test`
- Contraseña: `Belivers2026!`

Los capitanes pueden crear su propia cuenta desde la pantalla **Entrar**.

## Puntuación predeterminada
Cada kill vale 1 punto. Puntos por posición:
| Posición | Puntos |
|---|---:|
| 1.º | 12 |
| 2.º | 9 |
| 3.º | 8 |
| 4.º | 7 |
| 5.º | 6 |
| 6.º | 5 |
| 7.º | 4 |
| 8.º | 3 |
| 9.º | 2 |
| 10.º | 1 |
| 11.º o más | 0 |

El total de una ronda es kills + puntos por posición. Estos valores son una propuesta inicial y se pueden cambiar.

## Publicar en GitHub Pages
1. Crea un repositorio en GitHub.
2. Sube `index.html` y `README.md` a la raíz del repositorio.
3. Ve a **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**.
5. Selecciona la rama `main` y carpeta `/ (root)`.
6. Guarda y espera a que GitHub Pages publique el sitio.

## MUY IMPORTANTE: limitaciones de esta versión
Esta es una maqueta funcional de frontend. Los datos se guardan en `localStorage` del navegador:
- No se comparten entre los teléfonos o computadoras de los usuarios.
- Crear una cuenta aquí no crea una cuenta real en un servidor.
- La contraseña del administrador está en el código y no es segura.
- Los datos pueden perderse al borrar los datos del navegador.

**No usar como plataforma oficial con usuarios reales todavía.** GitHub Pages publica archivos estáticos; no proporciona por sí mismo una base de datos ni autenticación. Para el lanzamiento real hay que conectar Supabase (o un backend equivalente), crear autenticación segura y políticas de permisos: administradores gestionan resultados y torneos; capitanes gestionan su equipo y pueden crear salas. También conviene validar los resultados y registrar auditoría de cambios.

## Próximo paso para producción
Crear proyecto Supabase, configurar tablas `profiles`, `teams`, `team_members`, `rooms`, `tournaments`, `matches`, `results`, activar Row Level Security (RLS), y mover cualquier operación privilegiada al backend. Nunca poner claves secretas de servicio en el frontend.
