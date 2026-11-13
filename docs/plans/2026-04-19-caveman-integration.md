# Análisis e Integración: Caveman → Agent007

**Fecha:** 2026-04-19
**Rama destino:** `feat/caveman-skill` (por crear)
**Repositorio fuente:** https://github.com/JuliusBrussee/caveman.git

---

## ¿Qué es Caveman?

Caveman es un sistema de comunicación ultra-comprimida para agentes AI que reduce **~65-75% de tokens de salida** eliminando filler lingüístico mientras preserva precisión técnica.

Un paper de investigación de marzo 2026 demostró que "restringir modelos grandes a respuestas breves mejoró la precisión en 26 puntos porcentuales" en ciertos benchmarks.

### Transformación de ejemplo

- **Normal:** "Sure! I'd be happy to help. The issue you're experiencing is likely caused by..."
- **Caveman:** "Bug in auth middleware. Token expiry check use `<` not `<=`. Fix:"

---

## Skills Principales (4 + 1 help)

| Skill | Función | Invocación |
|-------|---------|------------|
| `caveman` | Modo de comunicación comprimida con niveles de intensidad | `/caveman [lite\|full\|ultra]` |
| `caveman-commit` | Commits ultra-concisos en Conventional Commits | `/caveman-commit` |
| `caveman-review` | Code review en una línea con prefijos de severidad | `/caveman-review` |
| `caveman-compress` | Comprime archivos .md/.txt al estilo caveman (~46% ahorro) | `/caveman:compress <filepath>` |
| `caveman-help` | Tarjeta de referencia rápida | `/caveman-help` |

### Niveles de Intensidad

| Modo | Estilo | Caso de uso |
|------|--------|-------------|
| **lite** | Profesional + ajustado. Elimina filler, mantiene artículos/oraciones completas | Ahorro conservador |
| **full** | Fragmentos OK, sinónimos cortos, elimina artículos (DEFAULT) | Modo estándar |
| **ultra** | Abreviaciones (DB/auth/req/res), flechas (X → Y), respuestas de una palabra | Compresión máxima |
| **wenyan-lite** | Registro clásico chino, elimina filler pero mantiene gramática | Eficiencia con estructura |
| **wenyan-full/ultra** | Compresión máxima en chino clásico con partículas (之/乃/為) | Compresión extrema |

### Reglas de Compresión

- **Eliminar:** artículos (a/an/the), filler (just/really/basically/actually/simply), cortesías (sure/certainly/of course/happy to), hedging
- **Patrón:** `[cosa] [acción] [razón]. [siguiente paso].`
- **Preservar:** términos técnicos, bloques de código, URLs, rutas de archivos, nombres propios

### Auto-Clarity (desactivación automática)

Caveman se desactiva automáticamente para:
- Warnings de seguridad
- Confirmaciones de acciones irreversibles
- Secuencias multi-paso donde fragmentos pueden causar confusión
- Cuando el usuario pide aclarar o repite pregunta

Luego reanuda el modo caveman.

---

## Hooks (3)

| Hook | Tipo | Función |
|------|------|---------|
| `caveman-activate.js` | SessionStart | Escribe modo activo en flag file, emite reglas como contexto |
| `caveman-mode-tracker.js` | UserPromptSubmit | Detecta cambios de modo via `/caveman` o lenguaje natural |
| `caveman-statusline.ps1/.sh` | StatusLine | Badge visual `[CAVEMAN]` o `[CAVEMAN:ULTRA]` |

### Comunicación entre hooks

```
SessionStart hook ──writes mode──▶ $CLAUDE_CONFIG_DIR/.caveman-active ◀──writes mode── UserPromptSubmit hook
                                                         │
                                                      reads
                                                         ▼
                                              Statusline script
                                            [CAVEMAN] / [CAVEMAN:ULTRA]
```

### Seguridad de Hooks

- Flag writes usan `safeWriteFlag()` para prevenir ataques symlink-clobber
- Lecturas validan tamaño (<64 bytes) y whitelist de modos
- Todos los hooks fallan silenciosamente (nunca bloquean la sesión)

---

## Viabilidad de Integración

### Veredicto: Totalmente viable, con alto valor

### Razones a favor

1. **Compatibilidad directa** — Caveman usa el mismo formato SKILL.md con frontmatter YAML que agent007. La migración es casi 1:1.

2. **Ahorro real de tokens** — Agent007 usa Opus (costoso). Reducir 65-75% de tokens de salida tiene impacto directo en costo y velocidad.

3. **Sin conflicto con skills existentes** — Caveman modifica el *estilo de respuesta*, no la lógica de trabajo. Las skills de workflow, SDD, arquitectura, etc. siguen funcionando igual.

4. **Hooks compatibles** — Agent007 ya tiene hooks en SessionStart y UserPromptSubmit. Los hooks de caveman se pueden integrar al sistema existente.

5. **Auto-clarity** — Se desactiva automáticamente para warnings de seguridad y acciones irreversibles, respetando las verification gates de agent007.

### Consideraciones y Riesgos

| Área | Detalle | Decisión requerida |
|------|---------|-------------------|
| **Commit skill** | Agent007 ya tiene `workflow/commit` con formato pipe-delimited (`Tipo\|IdTarea\|YYYYMMDD\|Descripción`). `caveman-commit` usa Conventional Commits. | ¿Incluir, adaptar al pipe-delimited, o excluir? |
| **Review skill** | Agent007 tiene `requesting-code-review` (two-stage). `caveman-review` es complementario (formato de comentarios PR). | Sin conflicto — incluir |
| **Compress skill** | Depende de la API de Claude y scripts Python. | Validar que funcione en el entorno |
| **Hooks** | Integrar con hooks existentes (`agent007-statusline.js`, `constraint-reinforcement.py`, etc.) | Evitar conflictos de flag files |
| **Modos wenyan** | Compresión en chino clásico — utilidad limitada para el contexto del proyecto | Considerar excluir |

---

## Plan de Implementación Propuesto

### Estructura de archivos

```
.claude/skills/
  caveman/
    caveman-core/SKILL.md      ← skill principal (modos lite/full/ultra/wenyan)
    caveman-review/SKILL.md    ← review de PR comprimido
    caveman-compress/SKILL.md  ← compresión de archivos md/txt
    caveman-help/SKILL.md      ← tarjeta de referencia rápida

hooks/
    caveman-activate.js        ← SessionStart hook
    caveman-mode-tracker.js    ← UserPromptSubmit hook
    caveman-config.js          ← módulo de configuración compartido
    caveman-statusline.ps1     ← StatusLine (Windows)
```

### Pasos

1. Crear rama `feat/caveman-skill` desde `main`
2. Crear directorio `caveman/` bajo `.claude/skills/`
3. Adaptar cada SKILL.md al formato y convenciones de agent007
4. Integrar hooks con el sistema existente de hooks
5. Actualizar `settings.json` con las entradas de hooks
6. Actualizar CLAUDE.md con los nuevos comandos disponibles
7. Actualizar el agent `frontend-ux-expert` o crear registro en el skill registry
8. Testear cada modo (lite/full/ultra)
9. Verificar que auto-clarity funcione con verification gates

### Decisiones pendientes

- [ ] ¿Incluir o excluir `caveman-commit`?
- [ ] ¿Modo por defecto? (lite/full/ultra)
- [ ] ¿Crear rama desde `main` o desde `feat/gsap-skills`?
- [ ] ¿Incluir modos wenyan?

---

## Benchmarks de Referencia (del repo original)

| Tarea | Tokens Normal | Tokens Caveman | Ahorro |
|-------|--------------|----------------|--------|
| React re-render explanation | 1,180 | 159 | 87% |
| Auth middleware fix | 704 | 121 | 83% |
| PostgreSQL setup | 2,347 | 380 | 84% |
| React error boundary | 3,454 | 456 | 87% |
| **Promedio** | **1,214** | **294** | **65%** |

---

## Arquitectura del Repo Fuente

### Fuentes de verdad (solo editar estos)

- `skills/caveman/SKILL.md` — comportamiento principal
- `rules/caveman-activate.md` — regla de auto-activación
- `skills/caveman-commit/SKILL.md` — skill de commit
- `skills/caveman-review/SKILL.md` — skill de review
- `skills/caveman-help/SKILL.md` — tarjeta de ayuda
- `caveman-compress/SKILL.md` — sub-skill de compresión

### Archivos auto-sincronizados (no editar)

Todos los archivos en `.cursor/`, `.windsurf/`, `.clinerules/`, `.github/copilot-instructions.md`, `caveman/SKILL.md`, `plugins/` son copias generadas por CI.

---

## Referencias

- **Repo:** https://github.com/JuliusBrussee/caveman
- **Clonado en:** `c:/Users/Juanes/Desktop/Proyectos/agent007/caveman/`
- **Licencia:** MIT
