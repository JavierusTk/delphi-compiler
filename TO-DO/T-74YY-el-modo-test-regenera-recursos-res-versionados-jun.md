---
id: T-74YY
origin: captura sin preguntar · integración y pruebas del diagnóstico de servicios
priority: media
scope: delphi-compiler 1.16, --test Win32 Release y recursos .res del proyecto
type: bug
verification: En un worktree de ensayo comparar huellas y estado Git antes y después
  de compilar ambos proyectos con --test, con y sin cambios locales previos en los
  recursos. Conservar su contenido original incluso en fallo.
---
# El modo --test regenera recursos .res versionados junto al proyecto de Protección

Captura sin preguntar. Surgió al compilar en Release la entrega de diagnóstico de servicios del 21-12-2026. En Packages290 309a3ea, los recursos de Principales/ServidorProteccion y ServidorProteccionCliente estaban limpios. Tras ejecutar delphi-compiler.exe con cada .dproj y --test --config=Release --platform=Win32, los binarios aparecieron en carpetas temporales pero los dos .res versionados variaron de 3176 a 3220 y de 4956 a 5012 bytes. Se restauraron únicamente esos dos recursos y se preservaron las ediciones previas de Gestión2000. Esto deja el árbol sucio y puede impedir la validación previa a la beta. CyberMAX:T-7ERY trata otro proyecto y BuildAll, cuyo envoltorio ya protege los recursos con Packages290/RestaurarRes.py. Revisar el aislamiento del modo --test, también en caso de fallo.
