# Fabricador de directivas

Skill para Claude que arma de principio a fin una **postulación a la directiva de un capítulo estudiantil IEEE**: CAS, RAS, PES, WIE, Computer Society y otros, en la Rama IEEE UPC u otra universidad.

Tú subes los documentos que Claude te pida y Claude hace todo lo demás:
- el **plan de trabajo** en Word y PDF, con la directiva, los directores, objetivos, estrategia económica, alianzas, actividades y cronograma;
- las **cartas de presentación y de compromiso** de cada integrante;
- el **ZIP** con una carpeta por integrante;
- el **correo de envío** a la Rama;
- la **subsanación de las observaciones** del Comité Electoral, si llegan.

Además, previene las observaciones más comunes de los comités electorales antes de enviar.

---

## Cómo instalarla

**Opción A: en Claude (claude.ai o la app de escritorio)**
1. Descarga [`postulacion-ieee-upc.zip`](./postulacion-ieee-upc.zip) desde este repositorio: entra al archivo y presiona el botón de descarga ("Download raw file"). No lo descomprimas.
2. En Claude, abre **Configuración > Capacidades** y activa **Ejecución de código y creación de archivos** (en la versión nueva aparece como "Crear y editar archivos").
3. Ve a **Personalizar > Skills** (claude.ai/customize/skills).
4. Presiona el botón **"+"**, luego **"+ Crear skill"** y después **"Subir una skill"**.
5. Selecciona el archivo `postulacion-ieee-upc.zip`.
6. Revisa que la skill aparezca en la lista y que esté **activada**.

En los planes Team o Enterprise, el administrador primero debe habilitar las skills en la configuración de la organización.

**Opción B: en Claude Code**
Copia la carpeta `postulacion-ieee-upc/` en `~/.claude/skills/`.

## Cómo usarla

No hace falta llamarla por su nombre: Claude la usa sola cuando detecta que vas a postular. Abre un chat nuevo y escribe algo como:

> Quiero postular a la presidencia de IEEE RAS UPC 2027 y el plazo vence hoy. Ayúdame con todo.

Claude te pedirá primero **las bases o la convocatoria de la Rama**, que puedes pasar como captura o como correo, y luego **toda la lista de documentos de una sola vez**. Súbelos como los tengas, sin renombrarlos. Claude los ordena.

## Qué tener listo (lo que más tarda)

Para cada integrante de la directiva (presidente, vicepresidente, secretario, tesorero):

| Documento | Dónde se consigue |
|---|---|
| IEEE Card (PDF) | Cuenta IEEE > Membership card |
| **Certificado de membresía de la sociedad** (CAS, RAS, etc.) | IEEE Collabratec > clic en tu nombre > Member Certificates > Download PDF |
| **Certificado de voluntariado** IEEE | Rama o capítulo donde fuiste voluntario |
| **Historial académico** | Mi UPC > Avance académico > **Historial de notas**: captura de **pantalla completa** con tu nombre arriba, la carrera, el promedio global y **cada periodo desplegado** |
| Foto de frente | Que sea buena y con fondo claro |
| Firma | Imagen PNG, para las cartas |
| Bio corta | Experiencia, logros y qué harás en el cargo |

Del **advisor** se necesitan su nombre, su título exacto, su IEEE Card y una foto.

> Observaciones frecuentes de los comités: no basta la IEEE Card, también se necesita la membresía de la sociedad; se deben adjuntar los certificados de voluntariado; y quien tenga cargos en otras agrupaciones debe declararlo en su carta. La skill ya lo contempla.

## Contenido del repositorio

```
postulacion-ieee-upc/
  SKILL.md                         instrucciones principales para Claude
  references/plan_de_trabajo.md    estructura del plan y consejos de maquetación en Word
  references/cartas_y_correos.md   modelos de cartas y correos
postulacion-ieee-upc.zip          la skill empaquetada, lista para subir a Claude
postulacion-ieee-upc.skill        el mismo paquete con otra extensión
```

## Si algo falla

- **"Internal server error" al subir la skill:** es un error de Claude, no del archivo. Prueba con otro navegador o más tarde.
- **No aparece la opción de skills:** revisa que esté activada la ejecución de código y creación de archivos en Configuración > Capacidades. En planes Team o Enterprise, pídele al administrador que habilite las skills.
- **Claude no usa la skill:** confirma que esté activada en Personalizar > Skills y menciona en tu mensaje que vas a postular a la directiva de un capítulo IEEE.
- **Subiste el archivo descomprimido:** Claude necesita el `.zip` tal como se descarga, con la carpeta `postulacion-ieee-upc/` adentro.

Las bases de cada convocatoria mandan: si piden algo distinto, Claude se adapta a lo que digan.
