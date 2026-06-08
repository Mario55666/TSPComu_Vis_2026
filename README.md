# Generador TSP — Comunicacion Audiovisual IDC

Aplicacion PWA (Progressive Web App) para la generacion del **Trabajo de Suficiencia Profesional (TSP)** del Programa de Estudios de **Comunicacion Audiovisual** del Instituto de Educacion Superior Publico "Diseno y Comunicacion" (IDC).

Permite a los egresados completar un formulario academico paso a paso y descargar dos documentos oficiales con los datos inyectados automaticamente:

| Archivo | Descripcion | Formato |
|---------|-------------|---------|
| Informe TSP | Documento academico completo (caratula, 4 capitulos, conclusiones, referencias APA) | Word (.docx) |
| Presentacion TSP | 15 diapositivas para sustentacion oral ante el Jurado Calificador | PowerPoint (.pptx) |

---

## Caracteristicas principales

- **100% Offline** — funciona sin conexion a internet despues de la primera carga
- **Inyeccion automatica** — los datos del formulario se insertan en las plantillas DOCX y PPTX preservando todos los estilos institucionales
- **Validaciones academicas** — verifica campos obligatorios, limites de palabras y formatos antes de generar
- **Asistente IA integrado** — sugerencias guia por cada campo (requisitos, prompt y ejemplo)
- **Generador APA 7.a** — citas bibliograficas con formato oficial
- **PWA instalable** — se puede instalar como aplicacion en Windows, macOS, Android e iOS

---

## Requisitos tecnicos

| Requisito | Version |
|-----------|---------|
| Navegador | Chrome 90+, Firefox 88+, Edge 90+, Safari 14+ |
| JavaScript | ES6+ |
| Conexion | Solo para la primera carga (archivos ~500 KB total) |

---

## Estructura del proyecto

```
/
|-- index.html              # Aplicacion principal (PWA)
|-- tpl-docx.js             # Plantilla DOCX embebida como base64
|-- tpl-pptx.js             # Plantilla PPTX embebida como base64 (futuro)
|-- sw.js                   # Service Worker para modo offline
|-- manifest.json           # Manifest de la PWA
|-- Logo_IDC.png            # Logo institucional
|-- InformeTSP.docx         # Plantilla Word de referencia
|-- mega-prompt-*.md        # Documentacion tecnica completa
|-- README.md               # Este archivo
```

---

## Como usar

### 1. Abrir la aplicacion

Abre `index.html` en cualquier navegador moderno. Puedes:

- **Opcion A:** Abrir directamente el archivo (`doble clic` en Windows/macOS)
- **Opcion B:** Servir con un servidor local simple:
  ```bash
  # Python 3
  python -m http.server 8000
  # Node.js
  npx serve .
  ```
- **Opcion C:** Desplegar en cualquier hosting estatico (GitHub Pages, Netlify, Vercel, etc.)

### 2. Completar el formulario

El formulario tiene **8 pasos** que guian al egresado a traves de toda la estructura del TSP:

1. **Caratula** — titulo, autor(es), DNI, correo, asesor, ano
2. **Dedicatoria** — dedicatoria y agradecimiento
3. **Resumen** — resumen ejecutivo, palabras clave, introduccion
4. **Capitulo 1** — bases teoricas, antecedentes, marco conceptual
5. **Capitulo 2** — descripcion de la organizacion, organigrama, manual de funciones
6. **Capitulo 3** — brief, concepto creativo, paleta visual, 4 fases de produccion
7. **Capitulo 4** — analisis de productos, hallazgos, plan de mejora
8. **Cierre** — conclusiones, recomendaciones, referencias APA

### 3. Usar el modo demo

Haz clic en **"Rellenar con ejemplo"** para cargar datos de ejemplo y ver como funciona la generacion de documentos. Los datos de ejemplo corresponden a un TSP sobre un cortometraje documental de artesanos textiles del Cusco.

### 4. Generar los documentos

Haz clic en:
- **"Descargar Word (.docx)"** — genera el informe TSP con todos los estilos institucionales
- **"Descargar PPTX"** — genera la presentacion para sustentacion (15 diapositivas)

Los archivos se descargan con nombre personalizado: `InformeTSP_ComAudiovisual_[Apellido]_[Ano].docx`

---

## Como funciona la inyeccion de datos

### Estrategia: reemplazo posicional con plantillas embebidas

```
Formulario HTML (40+ campos)
       |
       v
recolectar() --> validar() --> JSZip
                                    |
                          tpl-docx.js (base64)
                                    |
                              b64ToU8()
                                    |
                              JSZip.loadAsync()
                                    |
                         Reemplazo posicional <w:t>
                         (indices mapeados del XML)
                                    |
                              generateAsync()
                                    |
                              Descarga .docx
```

### Por que no `fetch()`?

`fetch('InformeTSP.docx')` falla silenciosamente al abrir el archivo localmente (`file:///`). La solucion es embeber la plantilla como **base64 en un archivo `.js` separado** (`tpl-docx.js`), que se carga con `<script src>` y funciona en cualquier entorno.

### Preservacion de estilos

- **NO** se genera el documento desde cero
- **SI** se descomprime la plantilla original, se reemplazan solo los textos por posicion (`<w:t>`), y se recompila
- Esto preserva: fuentes (Times New Roman), tablas con cabeceras azules IDC, sangria francesa APA, encabezados, pies de pagina, logo IDC, espaciado interlineal 1.5, margenes institucionales

---

## Mapa de campos del formulario

| Paso | Campo | Variable JS | Tipo | Obligatorio |
|------|-------|-------------|------|-------------|
| 1 | Titulo del TSP | `titulo` | Texto | Si |
| 1 | Autor principal | `autor` | Texto | Si |
| 1 | DNI | `dni` | Texto | Si |
| 1 | Correo institucional | `correo1` | Email | Si |
| 1 | Segundo autor | `autor2` | Texto | No |
| 1 | Asesor | `asesor` | Texto | Si |
| 1 | Ano | `anio` | Numero | Si |
| 2 | Dedicatoria | `dedicatoria` | Textarea | No |
| 2 | Agradecimiento | `agradecimiento` | Textarea | No |
| 3 | Resumen ejecutivo | `resumen` | Textarea | Si |
| 3 | Palabras clave | `palabrasClave` | Texto | Si |
| 3 | Introduccion | `introduccion` | Textarea | Si |
| 4 | Bases teoricas | `basesTeoricas` | Textarea | Si |
| 4 | Antecedentes | `antecedentes` | Textarea | Si |
| 4 | Marco conceptual | `marcoConceptual` | Textarea | Si |
| 5 | Descripcion org. | `descripOrg` | Textarea | Si |
| 5 | Organigrama | `organigrama` | Textarea | Si |
| 5 | Manual de funciones | `funciones[]` | Tabla | Si (min 1 fila) |
| 6 | Brief / Target | `target` | Textarea | Si |
| 6 | Forecasting | `forecasting` | Textarea | Si |
| 6 | Objetivo comercial | `objComercial` | Textarea | Si |
| 6 | Concepto creativo | `concepto` | Textarea | Si |
| 6 | Paleta visual | `paleta` | Textarea | Si |
| 6 | Fase 1-4 | `fase1` a `fase4` | Textarea | Si |
| 6 | Evidencias | `evidencias` | Textarea | Si |
| 7 | Analisis de productos | `analisisProductos` | Textarea | Si |
| 7 | Hallazgos | `hallazgos[]` | Tabla | Si (min 3 filas) |
| 7 | Plan de mejora | `planMejora[]` | Tabla | Si (min 3 filas) |
| 8 | Conclusion 1-3 | `conclusion1` a `conclusion3` | Textarea | Si |
| 8 | Recomendaciones (4) | `recSector`, `recEmpresa`, `recProfesionales`, `recAcademia` | Textarea | Si |
| 8 | Referencias APA | `referencias` | Textarea | Si |

---

## Marco normativo

| Documento | Descripcion |
|-----------|-------------|
| Ley Ndeg 30512 | Ley Universitaria que regula la titulacion profesional |
| D.S. Ndeg 010-2017-MINEDU | Reglamento de la Ley Universitaria |
| RVM Ndeg 164-2025 | Licencia del MINEDU para el funcionamiento del IDC |
| Memorando Multiple N. 05/JUI/IDC/2025-II | Disposiciones institucionales para el TSP |
| APA 7.a edicion | Normativa para referencias bibliograficas |

---

## Tecnologias utilizadas

| Tecnologia | Uso |
|------------|-----|
| Vanilla JavaScript (ES6+) | Logica de la aplicacion, manipulacion del DOM |
| JSZip 3.10.1 | Compresion/descompresion de archivos .docx y .pptx |
| CSS3 con variables CSS | Estilos responsivos y tema institucional |
| Service Worker | Funcionamiento offline (PWA) |
| Web App Manifest | Instalacion como aplicacion nativa |
| LocalStorage | Autoguardado del borrador |

---

## Solucion de problemas

### "Ningun boton funciona"

Verificar que `tpl-docx.js` existe en la misma carpeta que `index.html`. Si el archivo falta, regenerarlo:

```bash
python3 -c "
import base64
with open('InformeTSP.docx', 'rb') as f:
    b64 = base64.b64encode(f.read()).decode('ascii')
with open('tpl-docx.js', 'w') as f:
    f.write('const TPL_DOCX_B64=\'')
    for i in range(0, len(b64), 120):
        f.write(b64[i:i+120])
        if i + 120 < len(b64):
            f.write('\' +\\n \'')
    f.write('\';')
print('tpl-docx.js generado')
"
```

### "El archivo descargado esta vacio o corrupto"

Verificar que:
1. JSZip se cargo correctamente (requiere conexion a internet si se usa CDN)
2. `TPL_DOCX_B64` esta definido (comprobar con `console.log(TPL_DOCX_B64.length)` en DevTools)
3. El navegador soporta `Uint8Array` y `Blob` (navegadores modernos)

### "Los estilos no se ven bien en el documento generado"

Esto es normal si se abre el documento en una aplicacion que no soporte completamente OpenXML (como Google Docs o LibreOffice). Abrir siempre en **Microsoft Word 2016+** para visualizacion correcta.

---

## Creditos

| Rol | Responsable |
|-----|-------------|
| Coordinacion del Programa | Mg. Alejandro Seminario Campos |
| Jefatura de la Unidad de Investigacion | Mg. Mario Quiroz Martinez |
| Institucion | Instituto de Educacion Superior Publico "Diseno y Comunicacion" (IDC) |

---

## Licencia

(c) 2026 Instituto de Educacion Superior Publico "Diseno y Comunicacion" — Lima, Peru.

Todos los derechos reservados. Licenciado por el MINEDU — RVM N. 164-2025.

Este software es propiedad institucional del IDC y se distribuye exclusivamente para uso interno de egresados del Programa de Estudios de Comunicacion Audiovisual.
