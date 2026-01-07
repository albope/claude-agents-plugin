# Claude Agents Plugin

Sistema de subagentes reutilizable para proyectos React/TypeScript.

## Instalación

```bash
# Opción 1: Git submodule (recomendado)
git submodule add https://github.com/tu-usuario/claude-agents-plugin.git .claude/plugins/agents

# Opción 2: Copiar manualmente
cp -r claude-agents-plugin/agents .claude/plugins/
```

## Uso

Los agentes se cargan automáticamente. Invócalos con:

```bash
@orchestrator [tarea]
@reviewer [archivo]
@debug [error]
@docs [componente]
@security [scope]
@refactor [archivo]
@test [scope]
```

## Personalización por Proyecto

Crea `.claude/settings.local.json` en tu proyecto para sobrescribir configuración:

```json
{
  "extends": "./plugins/agents",
  "project": {
    "name": "mi-proyecto",
    "stack": "react-ts"
  }
}
```

## Agentes Incluidos

| Agente | Alias | Propósito |
|--------|-------|-----------|
| orchestrator | @orq | Coordina todos los agentes |
| code-reviewer | @reviewer | Revisa código y mejores prácticas |
| debugger | @debug | Diagnostica y resuelve bugs |
| docs-writer | @docs | Genera documentación |
| security-auditor | @security | Audita seguridad |
| refactorer | @refactor | Mejora estructura del código |
| test-architect | @test | Diseña y genera tests |
| **frontend-designer** | **@design, @ui** | **Diseño UI/UX de clase mundial** |
| **backend-architect** | **@backend, @api** | **APIs modernas y escalables** |

## 🎨 Frontend Designer

Crea interfaces de nivel premium inspiradas en Linear, Vercel, Stripe y Apple:

```bash
@design component Button --variant="premium"
@design page landing --style="linear"
@design system --tokens
@design darkmode src/components/
```

**Incluye:**
- Sistema de espaciado (8px grid)
- Tipografía profesional
- Paleta de colores sofisticada
- Componentes premium (Buttons, Cards, Inputs)
- Patrones de layout (Hero, Bento Grid)
- Animaciones sutiles

## ⚙️ Backend Architect

Diseña APIs production-ready inspiradas en Stripe y GitHub:

```bash
@backend endpoint POST /subscriptions
@backend crud subscriptions
@backend schema users
@backend openapi
```

**Incluye:**
- Stack moderno (Hono/Fastify + Drizzle/Prisma)
- Estructura de proyecto escalable
- Response format consistente
- Error handling elegante
- Auth y rate limiting
- Testing patterns
