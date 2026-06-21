# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario:** miquel.rossello
- **Fecha de entrega:** 21-06-2026
- **Repo auditado en la Parte A** Kotlin SpringBoot4 micro-service

---

## 1. Hallazgos de la auditoría (Parte A)

> 3-5 cosas que el agente **no pudo inferir** del código y que tendrías que decirle explícitamente.
> Redáctalas para que otra persona las entienda sin contexto adicional. **Sin código propietario ni secretos.**

1. Use case unit tests are behavioural tests that covers not only `application` folder but `domain` business rules aswell. So, we're not mocking domain here, we want to run it and validate its behaviour.
2. A unit test class must have always start with the same productive class name and suffix "Should"
3. When adding a feature flag, this must look for the UserId in order to allow/deny
4. Before introducing a new change, review /docs folder and if there's a misalignment propose a change there. This change must be approved by the user.

---

## 2. SKILL.md de la skill creada (Parte B)

> Pega aquí el contenido completo de tu `.claude/skills/<nombre-skill>/SKILL.md`
> (o enlaza al archivo en tu repositorio sandbox).

```markdown
---
name: docs-alignment
description: This skill is designed to help you align your documentation with the new requirements and scenarios. It will analyze your documentation and identify any discrepancies, missing information, or areas that need clarification to ensure that your documentation accurately reflects the intended functionality and behavior of the system.
---
# Docs Alignment

Analyze `/docs` directory files and compare them with the new changes introduced. You must identify any discrepancies, missing information, or areas that need clarification to ensure that the documentation accurately reflects the intended functionality and behavior of the system.

### Rules

- You must follow the existing structure and style of the documentation when making updates.
- Do not mix documentation related to product feature and technical documentation. Keep them separate and organized.

### Limits

- You can only make changes to the documentation files in the `/docs` directory. You cannot modify any other files or directories.
- Do not place sensitive information in the documentation. If you encounter any sensitive information, you must redact it, replace it with a placeholder and tell the user what you have done.

### Example 1

A new endpoint has been added to the API, but the documentation does not mention it. You should update the documentation to include this new endpoint, its purpose, and how it should be used following the existing structure.

### Example 2

Existing endpoint have been modified to allow for new parameters, but the documentation does not reflect these changes. You should update the documentation to include the new parameters, their purpose, and how they should be used following the existing structure.

### Example 3

A refactor has been made to the system, but the feature keeps the same behavior. You should only change documentation if there's technical documentation. If there's not, you should not change the documentation.
```

---

## 3. Diario de decisiones

*Skill creada:* Una skill para alinear la documentación cada vez que se introduce un cambio.

*Decisiones de diseño tomadas:*
  - Ejemplos
  - Limites claros

*Qué me resultó fácil:*
  - Escribir la skill en lenguaje natural
  - Pensando en ejemplos me hico reflexionar en especificar mejor el comportamiento de la skill

*Qué me resultó ambiguo o difícil de decidir:*
  - 

*Tiempo real invertido:*
  <1h

*Qué probarías si tuvieras más tiempo:*
  - Detallar una estructura de documentación, definiendo las convenciones del equipo/compañía para que el agente tenga mejores referencias de cómo escribirla
-

### Resultado de la prueba (Paso 8)

- ¿Se activó cuando lo esperabas? Sí
- ¿El resultado fue el que querías? Es bastante correcto, aunque se puede mejorar con mejor contexto de cómo estructurar la documentación, qué detalles incluir, etc.
- Si no, ¿qué crees que falló? (no la "arregles" — documenta el primer intento)
