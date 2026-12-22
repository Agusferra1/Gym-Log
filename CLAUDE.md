# GYM LOG — Brief para Claude Code

## 0. Quién es el usuario y cómo trabajar con él

- **Agus** (Agustín), 25 años, Buenos Aires. **No es programador.** Usa la app todos los días en el gym desde el celular (Android, Chrome, instalada como app).
- Hablale en **español rioplatense**, claro y sin jerga técnica. Si tenés que usar un término técnico, explicalo en una línea.
- **Trabajá por fases.** Al terminar cada fase: subí los cambios, explicale en 3-5 líneas qué cambió y **cómo probarlo en el celu**, y esperá su OK antes de seguir con la siguiente.
- **Preguntá antes de** borrar archivos, cambiar el formato de los datos guardados, o tomar decisiones de diseño que no estén en este documento.
- No sobre-ingenierices. Es una app personal que va a crecer a un puñado de amigos, no un producto masivo.

---

## 1. Regla de oro: NO PERDER DATOS

Agus tiene **más de 2 meses de entrenamientos registrados** en el navegador de su celular. Perderlos sería el peor resultado posible.

1. **Antes de cualquier cambio en la estructura de datos**, pedile que exporte sus datos (menú `⋯` → "COPIAR MIS DATOS") y te pase ese texto. Usalo para **probar la migración con sus datos reales** antes de subir nada.
2. Todo cambio de formato va con **función de migración automática** que convierta el formato viejo al nuevo al abrir la app, sin intervención del usuario. Nunca borres la clave vieja hasta que la nueva se haya escrito bien.
3. El **importar** tiene que seguir aceptando exportaciones del formato actual (v4) además del nuevo.
4. **Nunca renombres los IDs de ejercicio existentes** (`a1`…`c7`). El historial está atado a esos IDs. Ejercicios nuevos o alternativas = IDs nuevos.

---

## 2. Estado actual de la app (v5, desde la Fase 0) — verificalo leyendo el código

**Hosting:** GitHub Pages, repo `Agusferra1/Gym-Log`, rama `main`, carpeta raíz. Sin build: archivos estáticos.

**Archivos:**
- `index.html` — HTML + CSS.
- `rutina.js` — la rutina (`PLAN`), las variantes (`ALT`) y los tipos de peso (`EQ`). Sumar ejercicios o alternativas = editar acá.
- `datos.js` — formato v5, migración v4 → v5, verificación de la migración, guardar/cargar e interpretar exportaciones.
- `app.js` — interfaz y lógica de pantalla.
- `pruebas/probar-migracion.js` — `node pruebas/probar-migracion.js export.json` prueba la migración con una exportación real. **Nunca subas exportaciones reales al repo (es público).**
- `manifest.json` — PWA instalable.
- `sw.js` — service worker **cache-first**, cache llamado `gymlog-v7`.
- `icon-192.png`, `icon-512.png`
- `README.md` (no se usa)

**⚠️ Service worker:** como es cache-first, **cada vez que subas cambios tenés que subir el número de versión del cache en `sw.js`** (`gymlog-v7` → `gymlog-v8`, etc.) y agregar a `ASSETS` cualquier archivo nuevo. Si no, el celu sigue mostrando la versión vieja. Avisale a Agus que después de cada actualización cierre la app y la vuelva a abrir.

**Almacenamiento:** `localStorage`, clave `gymlog.v5`. Formato:

```js
{
  v: 5,
  ciclo: 7,                          // ciclo actual seleccionado
  sesiones: {
    "c6d1": {                        // c{ciclo}d{día 1|2|3}
      done: true,                    // sesión cerrada
      fecha: "2026-10-14",           // se anota al marcar la primera serie; null en sesiones viejas (no inventar)
      nota: "texto libre",
      ex: {
        "a1": {                      // ID del ejercicio de la rutina (lugar en el día)
          variante: "a1",            // qué se hizo: el mismo ID = original; "a1.algo" = alternativa (ALT)
          series: [ { w: "40", r: 10, d: true } ]   // w: peso (string), r: reps (string o número), d: marcada
        }
      }
    }
  },
  misEjercicios: {},                 // alternativas propias: { "a1.u…": {of, n, eq} }
  fijos: {},                         // alternativas fijas: { "a1": "a1.maquina" } (las sesiones nuevas arrancan con esa)
  medidas: [],                       // medidas corporales (Fase 2)
  objetivos: {}                      // objetivos (Fase 2)
}
```

- Las sesiones vacías (sin series, sin nota, sin fecha, sin cerrar) no se guardan.
- **Formato viejo (v4):** clave `gymlog.v3`, `{cycle, v:4, data:{c1d1:{done, ex:{a1:[series]}}}, notes:{c1d1:"..."}}`. Al abrir, si no existe `gymlog.v5`, se migra automáticamente y se verifica que no falte ninguna serie, nota ni sesión cerrada; si algo no cierra, la app no guarda nada. **`gymlog.v3` nunca se borra ni se modifica** (respaldo). La migración también convierte claves viejas `c1dA/B/C` → `c1d1/2/3`.
- Restaurar acepta archivo o texto, en formato v4 o v5; antes de pisar, guarda lo que había en `gymlog.v5.antes-de-restaurar`.
- Exportar: "Enviar mis datos" (menú de compartir de Android), "Descargar archivo" y "Copiar como texto". El archivo es `.txt` porque Android no deja compartir `.json`. **El celu tiene límite para copiar texto largo**: preferir siempre el archivo.
- Historial de Agus corregido con sus notas: ciclo 4 día 1 el remo fue en máquina (`a2.lowrow`); ciclo 5 día 1 en vez de goblet hizo extensión de piernas (`a3.legext`).

**Lógica de sugerencia actual:** compara la serie N con la serie N de la última vez que se hizo ese mismo ejercicio (si está en dos días, comparten historial con el campo `h` de `rutina.js`):
- reps ≥ tope del rango → "Subí 2,5 kg"
- reps dentro del rango → "Mantené el peso, sumá reps"
- reps debajo del rango → "Mantené, recuperá el rango"

Esto es **doble progresión** y está bien: no lo cambies.

**Convención de pesos (no cambiar):**

| Tipo (`eq`) | Qué se anota |
|---|---|
| `side` | Peso de **un lado** de la barra |
| `db` | Peso de **una** mancuerna |
| `stack` | Lo que marca el stack de la máquina |
| `bw` | Peso **extra** (0 = solo peso corporal) |

Ejercicios con `t: 1` son por tiempo (segundos) y no tienen peso.

**Otras funciones existentes:** anillo de progreso de la sesión, volumen (peso × reps) del día y del ciclo con % vs ciclo anterior, historial del peso máximo por ejercicio (últimos 6 ciclos), panel de progreso 📊, timer de descanso de 2:30 (botón +30s para llegar a 3:00): cuenta contra la hora real, mantiene la pantalla prendida mientras corre (Wake Lock) y al llegar a 0 vibra y hace un pitido generado con Web Audio (sin archivo). Con el celu bloqueado una web no puede sonar: por eso se mantiene la pantalla prendida, notas por sesión, exportar/importar, link a YouTube con la técnica de cada ejercicio.

---

## 3. La rutina actual (full body 3 días, desde el ciclo 14 día 2 · dic 2026)

Todo a 3 series. El ID es el **lugar** en el día; `def` en `rutina.js` dice qué variante es hoy la de la rutina. El ejercicio base (`a3` goblet, `a5` tríceps en polea, `a6` curl con barra, `b5` laterales con mancuerna, `c2` remo en polea angosto, `c6` curl concentrado) queda para el historial. `nuevo:1` = sumado después (no aparece en sesiones ya cerradas).

| DÍA 1 · Press banca | DÍA 2 · Peso muerto rumano | DÍA 3 · Sentadilla |
|---|---|---|
| a1 Press banca con barra 8-10 | b1 Peso muerto rumano 10-12 | c1 Sentadilla libre 8-10 |
| a2 Remo mancuerna 10-12 (Agus tiene fijo Low Row) | b2 Jalón al pecho 10-12 | c2.ancho Remo polea agarre ancho 10-12 |
| a3.legext Extensión de piernas 10-12 | b3 Press inclinado mancuernas 10-12 | c3 Fondos en paralelas 8-12 |
| a8 Gemelos de pie 12-15 | b4 Prensa 12-15 | c8 Aperturas peck deck 12-15 |
| a4 Press militar mancuernas 10-12 | b5.polea Laterales en polea 12-15 | c4 Curl femoral acostado 12-15 |
| a5.overpolea Tríceps sobre la cabeza 12-15 | b6 Curl martillo 10-12 | c5 Face pull 15-20 |
| a6.laterales Laterales en polea 12-15 | b8 Tríceps en polea 12-15 (historial de `a5`) | c6.scott Curl Scott 10-12 |
| a7 Plancha 45 s | b7 Elevación de piernas 10-15 | c7 Rueda abdominal 10-15 |

**Decisiones ya tomadas (no reabrir sin que él lo pida):**
- 3 días por semana (nunca pudo sostener 5). Full body, no PPL: más frecuencia por músculo, mejor para definición.
- Sin cardio en la rutina de gym. Objetivo de 8.000-10.000 pasos diarios aparte.
- Objetivo físico: atlético y definido, tipo V-taper (referencia: Clive Rosfield de FFXVI). Prioridades: deltoide lateral, dorsal, bajar grasa de cintura.

---

## 4. Diseño (mantener)

- Fondo casi negro (`#08080A`), superficies `#111114` / `#18181D`.
- Acento: **gradiente "brasa"** `#FF9A3D → #FF5A2C → #D8202B` (135°).
- Tipografías: **Bebas Neue** (títulos), **DM Mono** (datos y etiquetas), **Inter** (texto).
- **Contraste mínimo 4,5:1 en todo texto.** En una versión anterior hubo texto gris casi invisible y fue la queja principal. El gris más tenue permitido es `#7C7A86` sobre el fondo.
- Mobile-first, uso con una mano, botones de al menos 36 px de alto.
- Podés dividir el código en varios archivos (`app.js`, `styles.css`, `data/rutina.js`…) si mejora el mantenimiento. **Sin frameworks ni build step**: tiene que seguir funcionando subiendo archivos a GitHub Pages tal cual.

---

## 5. Lo que hay que hacer — por fases

### FASE 0 · Diagnóstico y base (sin cambios visibles)

1. Leé todo el código y confirmá que coincide con la sección 2. Reportá diferencias.
2. Pedile a Agus su exportación de datos.
3. Proponé el **nuevo formato de datos (v5)** que soporte todo lo de las fases siguientes: variantes por ejercicio, fechas, perfiles, medidas corporales y objetivos. Mostráselo explicado en criollo antes de implementarlo.
4. Escribí la migración v4 → v5 y probala con sus datos reales (por ejemplo con Node + jsdom o Playwright).
5. Separá la definición de la rutina del código de la interfaz, para que sumar ejercicios o alternativas sea editar datos y no lógica.
6. A partir de acá, **registrá la fecha** de cada sesión (cuando se marca la primera serie). Las sesiones viejas quedan sin fecha: está bien, no inventes fechas.

### FASE 1 · Mejoras rápidas

**1.1 Alternativas de ejercicios — HECHO**
- Implementado: botón "⇄ cambiar ejercicio" en cada tarjeta → hoja con original + `ALT` (en `rutina.js`) + `misEjercicios`, cada una con "▶ técnica" y "último: X kg · C#". Sugerencia e historial buscan la última vez que se hizo **esa variante** (`previo()` en `app.js`). Alternativas con `inv:1` (asistidas) sugieren bajar la asistencia. Core: "Plancha con peso" se reemplazó por "Plancha lateral" (el formato no guarda peso en ejercicios por tiempo).
- Cada ejercicio muestra un botón "Cambiar ejercicio" con 2-4 alternativas **del mismo patrón de movimiento**.
- La app guarda **qué variante se hizo en cada sesión**. La sugerencia de peso y el historial se calculan **por variante** (no comparar press banca con flexiones).
- Permitir agregar una alternativa propia escribiendo el nombre y eligiendo su tipo de peso.
- **Decidido con Agus (opción C):** por defecto el cambio dura **solo esa sesión**; con la casilla "Dejar fijo para las próximas sesiones" queda fijo (`fijos`) hasta que elija el original con la casilla tildada. Cada alternativa tiene su propio botón "▶ ver técnica". Sugerencia e historial: usar la última vez que se hizo **esa variante**.
- Alternativas sugeridas (revisalas, podés ajustarlas):

| Original | Alternativas |
|---|---|
| Press banca con barra | Press banca con mancuernas · Press en máquina · Flexiones |
| Remo mancuerna un brazo | Remo con barra · Remo en máquina · Remo pecho apoyado |
| Sentadilla goblet | Prensa · Sentadilla en Smith · Sentadilla búlgara |
| Press militar mancuernas | Press militar con barra · Press de hombros en máquina |
| Extensión tríceps polea | Press francés · Extensión sobre la cabeza con mancuerna · Fondos en banco |
| Curl bíceps con barra | Curl con barra Z · Curl con mancuernas · Curl en polea |
| Peso muerto rumano | RDL con mancuernas · Peso muerto convencional · Hip thrust |
| Jalón al pecho | Dominadas · Dominadas asistidas · Jalón agarre neutro |
| Press inclinado mancuernas | Press inclinado con barra · Press inclinado en Smith o máquina |
| Prensa de piernas | Sentadilla hack · Sentadilla en Smith · Sentadilla búlgara |
| Elevaciones laterales | Laterales en polea · Laterales en máquina |
| Curl martillo | Curl martillo en polea con cuerda · Curl invertido |
| Sentadilla libre | Sentadilla en Smith · Sentadilla hack · Prensa |
| Remo en polea baja | Remo en máquina · Remo con barra · Remo pecho apoyado |
| Fondos en paralelas | Fondos asistidos en máquina · Press cerrado con barra · Fondos en banco |
| Curl femoral acostado | Curl femoral sentado · Curl femoral de pie |
| Face pull | Pájaros con mancuernas · Peck deck inverso |
| Curl concentrado | Curl en banco Scott · Curl en polea |
| Plancha / Elevación de piernas / Rueda | Crunch en polea · Dead bug · Elevación de piernas en paralelas · Plancha con peso |

**1.2 Ver peso por serie del ciclo anterior**
- Botón opcional "Ver ciclo anterior" en cada ejercicio que muestre, al lado de cada serie actual, el peso y reps de **esa misma serie** en el ciclo anterior. Los datos ya existen.

**1.3 Renombrar los días (HECHO) y etiquetar patrones (falta)**
- Hoy dice "énfasis empuje" y el día tiene ejercicios de tirón, lo que confunde. En full body es correcto que cada día mezcle patrones; el problema es la etiqueta.
- Nombrá cada día por su **ejercicio principal**: "DÍA 1 · Press banca", "DÍA 2 · Peso muerto rumano", "DÍA 3 · Sentadilla". Subtítulo: "Full body".
- Cada ejercicio lleva una etiqueta chica de patrón: **Empuje / Tirón / Pierna / Core**.

**1.4 Bloque de core al final**
- Los ejercicios de core (a7, b7, c7) pasan a un bloque visual separado al final: "CIERRE · CORE". **No opcional**: cuenta para el progreso de la sesión.
- Texto corto en el bloque explicando por qué: no queman grasa de la panza (eso lo hace la dieta), pero desarrollan el recto abdominal, y un abdomen más desarrollado se marca con más porcentaje de grasa. Agus tiende a saltearlos.

**1.5 Frase del día**
- Una frase motivadora por sesión, rotando.
- Solo **frases originales** escritas por vos o de **autores clásicos de dominio público** (Séneca, Marco Aurelio, Epicteto, etc.). Nada de citas de libros, películas o personas actuales.
- Tono: directo, sobre constancia y disciplina, sin cursilería.

**1.6 Descanso — RESUELTO**
- Agus descansa 2:30 a 3 min en todos los ejercicios. El timer arranca en 2:30 (`REST` en `app.js`) y con "+30s" llega a 3:00. No diferenciar por ejercicio salvo que él lo pida.

### FASE 2 · Estadísticas, objetivos y medidas

**2.1 Vista general**
- Evolución desde el primer ciclo: volumen por ciclo, sesiones completadas.
- Ranking de ejercicios: **los que más progresaron y los estancados**. Para comparar series con distinta cantidad de reps usá 1RM estimado (fórmula de Epley: `peso × (1 + reps/30)`).
- **Ejercicios que casi no hace** (cuántas veces se salteó o se dejó vacío cada uno).
- Aclaración visible: el volumen es para comparar ciclos entre sí, no son kilos reales levantados (por la convención "por lado" / "una mancuerna").

**2.2 Objetivos y casillas**
- Objetivos semanales tildables, por ejemplo: "Fui 3 veces esta semana", "Hice el cierre de core", "Subí reps o peso en al menos un ejercicio". Se calculan solos con las fechas registradas desde la Fase 0.
- Racha de semanas cumplidas.

**2.3 Medidas corporales**
- Registro fechado de: peso, % grasa, % músculo y grasa visceral (de su balanza de bioimpedancia), cintura a la altura del ombligo, contorno de hombros, muñeca, tobillo (opcional), envergadura y altura.
- Calculados automáticos:
  - **Hombro / cintura** (la métrica del V-taper; referencia estética habitual ≈ 1,6). Es la métrica principal para su objetivo: mostrar su evolución en un gráfico.
  - **Estructura ósea** = altura ÷ muñeca (hombres: >10,4 pequeña · 9,6-10,4 media · <9,6 grande).
  - Cintura / altura.
- Datos actuales de referencia de Agus (pre-cargalos solo si él confirma): altura 180 cm, muñeca 18 cm, envergadura 170 cm, hombros 123 cm, cintura 101 cm, peso 85,4 kg y 24,4 % grasa (21/08/2026).
- Aclaración visible: la balanza de bioimpedancia varía bastante día a día. Recomendar medirse siempre igual (en ayunas, misma hora) y mirar la **tendencia**, no el número suelto.

### FASE 3 · Perfiles para amigos — DESCARTADA

**Decidido con Agus:** no hacen falta perfiles. Nadie más usa su celu; cada amigo instala la app en **su** teléfono y tiene sus propios datos (eso ya funciona). No agregar selector de perfiles salvo que él lo pida.

**Fuera de alcance salvo que Agus lo pida explícitamente:** cuentas con login, sincronización en la nube, ver el progreso de otros. Si lo pide, primero explicale los costos (servidor, privacidad de los datos de sus amigos, mantenimiento) y las opciones, antes de escribir código.

---

## 6. Checklist antes de cada entrega

- [ ] Probado con los datos reales exportados de Agus (si la fase toca datos).
- [ ] La migración no pierde ninguna serie, nota ni ciclo.
- [ ] Exportar → importar funciona con el formato nuevo **y** con el v4.
- [ ] Versión del cache en `sw.js` actualizada.
- [ ] Contraste de texto ≥ 4,5:1 y se ve bien a 360 px de ancho.
- [ ] Mensaje a Agus: qué cambió, cómo probarlo, y recordatorio de cerrar y reabrir la app.
