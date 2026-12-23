# CargaTermica

Cálculo de carga térmica para cámaras frigoríficas, salas de proceso y recintos refrigerados.
Desarrollado por R-Eficiencia SpA.

- Asistente de 8 etapas: producto, temperaturas, clima, dimensiones, aislamiento, puertas, iluminación, personas y motores.
- Desglose de cada componente de la carga y capacidad requerida del equipo.
- Mejoras recalculadas con el mismo motor (por ejemplo, cambiar una puerta) y su efecto en el equipo.
- Perfil horario de 24 horas e informe en PDF.
- Se conecta a Claude Code (servidor MCP): describes la cámara con tus palabras y Claude hace el cálculo con el programa.

## Descarga

**[Descargar la última versión](../../releases/latest)** → archivo `CargaTermica_x.y.z.zip`.

## Instalarlo en Claude Code

Copia este mensaje completo, pégalo en Claude Code y él lo descarga y lo conecta:

```text
Instala Carga Térmica 3.22.0 en mi Windows y conéctala a Claude Code como servidor MCP.

1. Descarga https://github.com/arielcuevasr/cargatermica/releases/download/v3.22.0/CargaTermica_3.22.0.zip en mi carpeta temporal, con curl.exe -fL.
2. Comprueba que su SHA-256 sea A320A4B1EEE1A5EC1BC6C290B5B97960FA7057DBF79ECEB908A1552ACAB2755B. Si no coincide, detente y avísame.
3. Extráelo con Expand-Archive de PowerShell en una carpeta nueva llamada CargaTermica-3.22.0, dentro de mi carpeta de usuario. Si ya existe, no borres nada y avísame.
4. Conéctala para todos mis proyectos, con las comillas tal como van aquí:
   claude mcp add --scope user carga-termica '--' "<ruta completa>\CargaTermica-3.22.0\CargaTermica\CargaTermica.exe" --mcp
   Si ya hay un servidor carga-termica, antes quítalo con: claude mcp remove --scope user carga-termica
   Si no existe el comando claude, agrega esa misma entrada en "mcpServers" del archivo .claude.json de mi carpeta de usuario, con un respaldo antes.
5. Revisa con claude mcp list que diga Connected y recuérdame abrir una conversación nueva para usarla.
```

Después abre una conversación nueva y pide, por ejemplo:

> Calcula la carga térmica de una cámara de cerezas. Mide 14 × 10 m y 5 m de alto, a 0 °C y 92 % de humedad. Afuera hay 32 °C y 40 %. Entran 12.000 kg al día a 25 °C, en cajas plásticas, y se enfrían en 24 h. Tiene una puerta de 2,4 × 3 m con cortina de tiras, abierta 3 minutos por hora. Muros y techo de poliuretano de 100 mm, piso de concreto. Trabajan 2 personas, sin grúas, con luces LED y 4 ventiladores de 1,1 kW.

Si ya descargaste el programa, también puedes hacer doble clic en `CONECTAR-CON-CLAUDE.cmd`, dentro de la carpeta `CargaTermica`.

## Cómo usarlo sin Claude

1. Extrae **todo** el zip en una carpeta (clic derecho → «Extraer todo...»). No lo abras desde dentro del zip.
2. Abre la carpeta `CargaTermica` y haz doble clic en `CargaTermica.exe`.
3. La primera vez, Windows puede mostrar «Windows protegió su PC». Es normal en programas nuevos: haz clic en «Más información» y luego en «Ejecutar de todas formas».
4. Se abre una ventana negra y luego tu navegador con la aplicación. Deja la ventana negra abierta mientras trabajas; al cerrarla, la aplicación se cierra.

**Requisitos:** Windows 10 u 11 de 64 bits. No requiere instalación ni permisos de administrador.

Tus cálculos se guardan en `%LOCALAPPDATA%\CargaTermica` y se mantienen al actualizar.

## Actualizar

Cierra la aplicación, borra la carpeta `CargaTermica` anterior y extrae la nueva. Si la tenías conectada a Claude Code, vuelve a pegar el mensaje de arriba.

## Origen

Todo partió con la planilla de Excel con macros que creó **Viviana Pérez Escobar**. Con los años se fue depurando, sumó mejoras y se convirtió en este programa.

## Contacto

[www.reficiencia.cl](https://www.reficiencia.cl)
