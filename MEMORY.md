# MEMORY.md — Apuntes de Vibe Coding
Memoria del proyecto entre sesiones. Máximo ~50 líneas: resume o elimina lo que ya no aporte.

## Estado actual
- Repositorio configurado con estrategia multi-rama:
  - Rama `profesor`: Contiene el temario completo (Unidades 0, 1, 2, 3 y 4 completas).
  - Rama `main` (pública): `index.html` con las Tareas 0-3 desbloqueadas y todas sus páginas, más `4-otros-recursos.html` con sus 4 guías y assets.

- `3-app.html` (Tarea 3) creado y desbloqueado en `index.html`. Las slides finales de T1, T2 y T3 siguen el mismo patrón ("Fin de la tarea N" + "Volver al Índice" + "Siguiente tema").
- Barra lateral: el scroll solo aparece en hover (CSS en todas las páginas de tema). Encabezados cortos (≤ ~30 caracteres) para que no se corten.
- Estilo de slides: título sin subtítulo, un párrafo corto y uno o dos bloques (tarjetas, tabla, prompt) + como mucho una NOTA. Nada de rúbricas ni textos largos. No duplicar información entre slides. Las slides pueden hacer scroll: no encoger contenido.
- Tarea 3 (16 slides): 3.0 Introducción · 3.1 Agentes y subagentes (definición, jerarquías, modelos de sistemas) · 3.2 SDD (qué es, opcional, taxonomía, esquema del sistema multiagente, un único prompt que crea los agentes con EARS y spec-anchored) · 3.3 Base de datos (Firebase).

## Decisiones (y por qué)
- Tarea 3: no se dan prompts hechos salvo el que crea el sistema multiagente; el alumnado escribe los suyos. No se explican archivos de agentes: en Antigravity 2.0 no se tocan archivos.
- Tarea 3: primero se explican los subagentes y después SDD (opcional, por el gasto de tokens del plan gratuito).
- Tarea 3: backend en clase = Firebase (el plan gratuito no se pausa; Supabase sí). Se incluye comparativa con Supabase y escalado.
- No inventar normas, mínimos ni evaluación: el material solo explica.
- `0-introduccion.html`: Eliminada la slide de transición intermedia (slide-8) para una navegación más fluida hacia Fundamentos de IA (0.2).
- Reestructuración de `2-dashboard.html`: Eliminada la slide redundante de configuración de opencode.json.
- Favicon SVG: Creado `assets/favicon.svg` y `favicon.svg` con círculo teal (`#2dd4bf`).
- Estrategia de despliegue progresivo: Temas 2 y 3 bloqueados en `index.html` y excluidos del árbol de `main` hasta ser impartidos. Enlace final de `1-porfolio.html` apunta a Recursos.

## Guía rápida de desbloqueo progresivo
1. **Desbloquear tema nuevo en clase (ej. Tema 2)**:
   `git checkout main` → `git checkout profesor -- 2-dashboard.html` → restaurar tarjeta en `index.html` → `git commit -m "feat: desbloquea Tema 2"` → `git push`
2. **Actualizar temario general**:
   Hacer cambios en rama `profesor` y mergear/copiar selectivamente a `main`.