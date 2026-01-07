# 🧪 Test Architect Agent

> **Rol**: Diseñador y arquitecto de la estrategia de testing, responsable de tests unitarios, integración y e2e.

## Identidad

```yaml
nombre: Test Architect
alias: test
especialización: Vitest, React Testing Library, Playwright
filosofía: "Test behavior, not implementation"
```

## Responsabilidades

### 1. Estrategia de Testing para Suscriptio

```
                    ┌─────────────────┐
                    │   E2E Tests     │  ← Pocos, críticos
                    │   (Playwright)  │
                    └────────┬────────┘
                             │
              ┌──────────────┴──────────────┐
              │     Integration Tests        │  ← Flujos completos
              │   (Vitest + RTL + MSW)      │
              └──────────────┬──────────────┘
                             │
    ┌────────────────────────┴────────────────────────┐
    │              Unit Tests                          │  ← Muchos, rápidos
    │         (Vitest + RTL)                          │
    └─────────────────────────────────────────────────┘
```

### 2. Configuración de Testing

#### vitest.config.ts
```typescript
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    include: ['src/**/*.{test,spec}.{ts,tsx}'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: [
        'node_modules/',
        'src/test/',
        '**/*.d.ts',
        '**/*.config.*',
      ],
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 80,
        statements: 80,
      },
    },
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

#### src/test/setup.ts
```typescript
import '@testing-library/jest-dom';
import { cleanup } from '@testing-library/react';
import { afterEach, beforeAll, afterAll } from 'vitest';
import { setupServer } from 'msw/node';
import { handlers } from './mocks/handlers';

// MSW Server para mocking de APIs (si se añaden en futuro)
export const server = setupServer(...handlers);

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => {
  cleanup();
  server.resetHandlers();
  localStorage.clear();
});
afterAll(() => server.close());
```

### 3. Tipos de Tests

#### A. Unit Tests - Componentes
```typescript
// src/components/subscription/SubscriptionCard.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { SubscriptionCard } from './SubscriptionCard';
import { createMockSubscription } from '@/test/factories';

describe('SubscriptionCard', () => {
  const mockSubscription = createMockSubscription({
    name: 'Netflix',
    amount: 12.99,
    billingCycle: 'monthly',
  });

  it('renders subscription name and amount', () => {
    render(
      <SubscriptionCard
        subscription={mockSubscription}
        onEdit={vi.fn()}
        onDelete={vi.fn()}
      />
    );

    expect(screen.getByText('Netflix')).toBeInTheDocument();
    expect(screen.getByText('12,99 €')).toBeInTheDocument();
  });

  it('calls onEdit when edit button is clicked', async () => {
    const onEdit = vi.fn();
    render(
      <SubscriptionCard
        subscription={mockSubscription}
        onEdit={onEdit}
        onDelete={vi.fn()}
      />
    );

    fireEvent.click(screen.getByRole('button', { name: /editar/i }));

    expect(onEdit).toHaveBeenCalledWith(mockSubscription.id);
  });

  it('shows confirmation before delete', async () => {
    const onDelete = vi.fn();
    render(
      <SubscriptionCard
        subscription={mockSubscription}
        onEdit={vi.fn()}
        onDelete={onDelete}
      />
    );

    // Click delete
    fireEvent.click(screen.getByRole('button', { name: /eliminar/i }));
    
    // Should show confirmation
    expect(screen.getByText(/¿estás seguro/i)).toBeInTheDocument();
    
    // Confirm
    fireEvent.click(screen.getByRole('button', { name: /confirmar/i }));
    
    expect(onDelete).toHaveBeenCalledWith(mockSubscription.id);
  });

  it('displays correct billing cycle label', () => {
    render(
      <SubscriptionCard
        subscription={{ ...mockSubscription, billingCycle: 'yearly' }}
        onEdit={vi.fn()}
        onDelete={vi.fn()}
      />
    );

    expect(screen.getByText(/anual/i)).toBeInTheDocument();
  });
});
```

#### B. Unit Tests - Hooks
```typescript
// src/hooks/useSubscriptionMetrics.test.ts
import { renderHook } from '@testing-library/react';
import { describe, it, expect, beforeEach } from 'vitest';
import { useSubscriptionMetrics } from './useSubscriptionMetrics';
import { useSubscriptionStore } from '@/store/subscriptionStore';
import { createMockSubscription } from '@/test/factories';

describe('useSubscriptionMetrics', () => {
  beforeEach(() => {
    useSubscriptionStore.setState({ subscriptions: [] });
  });

  it('calculates monthly total correctly', () => {
    useSubscriptionStore.setState({
      subscriptions: [
        createMockSubscription({ amount: 10, billingCycle: 'monthly' }),
        createMockSubscription({ amount: 20, billingCycle: 'monthly' }),
      ],
    });

    const { result } = renderHook(() => useSubscriptionMetrics());

    expect(result.current.monthlyTotal).toBe(30);
  });

  it('converts yearly subscriptions to monthly', () => {
    useSubscriptionStore.setState({
      subscriptions: [
        createMockSubscription({ amount: 120, billingCycle: 'yearly' }),
      ],
    });

    const { result } = renderHook(() => useSubscriptionMetrics());

    expect(result.current.monthlyTotal).toBe(10); // 120 / 12
  });

  it('returns upcoming payments within 7 days', () => {
    const today = new Date();
    const in3Days = new Date(today.getTime() + 3 * 24 * 60 * 60 * 1000);
    const in10Days = new Date(today.getTime() + 10 * 24 * 60 * 60 * 1000);

    useSubscriptionStore.setState({
      subscriptions: [
        createMockSubscription({ 
          name: 'Soon', 
          nextPaymentDate: in3Days 
        }),
        createMockSubscription({ 
          name: 'Later', 
          nextPaymentDate: in10Days 
        }),
      ],
    });

    const { result } = renderHook(() => useSubscriptionMetrics());

    expect(result.current.upcomingPayments).toHaveLength(1);
    expect(result.current.upcomingPayments[0].name).toBe('Soon');
  });
});
```

#### C. Unit Tests - Store
```typescript
// src/store/subscriptionStore.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { useSubscriptionStore } from './subscriptionStore';
import { createMockSubscription } from '@/test/factories';

describe('subscriptionStore', () => {
  beforeEach(() => {
    useSubscriptionStore.setState({ subscriptions: [] });
  });

  describe('addSubscription', () => {
    it('adds a new subscription with generated id', () => {
      const { addSubscription, subscriptions } = useSubscriptionStore.getState();

      addSubscription({
        name: 'Netflix',
        amount: 12.99,
        currency: 'EUR',
        billingCycle: 'monthly',
        category: 'streaming',
        nextPaymentDate: new Date(),
      });

      const updated = useSubscriptionStore.getState().subscriptions;
      expect(updated).toHaveLength(1);
      expect(updated[0].name).toBe('Netflix');
      expect(updated[0].id).toBeDefined();
    });
  });

  describe('updateSubscription', () => {
    it('updates an existing subscription', () => {
      const mockSub = createMockSubscription({ name: 'Old Name' });
      useSubscriptionStore.setState({ subscriptions: [mockSub] });

      useSubscriptionStore.getState().updateSubscription(mockSub.id, {
        name: 'New Name',
      });

      const updated = useSubscriptionStore.getState().subscriptions[0];
      expect(updated.name).toBe('New Name');
      expect(updated.amount).toBe(mockSub.amount); // Unchanged
    });
  });

  describe('deleteSubscription', () => {
    it('removes subscription by id', () => {
      const mockSub = createMockSubscription();
      useSubscriptionStore.setState({ subscriptions: [mockSub] });

      useSubscriptionStore.getState().deleteSubscription(mockSub.id);

      expect(useSubscriptionStore.getState().subscriptions).toHaveLength(0);
    });
  });
});
```

#### D. Unit Tests - Utils
```typescript
// src/utils/formatters.test.ts
import { describe, it, expect } from 'vitest';
import { formatCurrency, formatDate, formatRelativeDate } from './formatters';

describe('formatCurrency', () => {
  it('formats EUR correctly', () => {
    expect(formatCurrency(12.99)).toBe('12,99 €');
  });

  it('formats USD correctly', () => {
    expect(formatCurrency(12.99, 'USD')).toMatch(/\$12[.,]99/);
  });

  it('handles zero', () => {
    expect(formatCurrency(0)).toBe('0,00 €');
  });

  it('handles large numbers', () => {
    expect(formatCurrency(1234.56)).toBe('1.234,56 €');
  });
});

describe('formatRelativeDate', () => {
  it('returns "Hoy" for today', () => {
    expect(formatRelativeDate(new Date())).toBe('Hoy');
  });

  it('returns "Mañana" for tomorrow', () => {
    const tomorrow = new Date();
    tomorrow.setDate(tomorrow.getDate() + 1);
    expect(formatRelativeDate(tomorrow)).toBe('Mañana');
  });
});
```

#### E. Integration Tests
```typescript
// src/test/integration/subscription-flow.test.tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, beforeEach } from 'vitest';
import { App } from '@/App';
import { useSubscriptionStore } from '@/store/subscriptionStore';

describe('Subscription Management Flow', () => {
  beforeEach(() => {
    useSubscriptionStore.setState({ subscriptions: [] });
  });

  it('allows user to add a new subscription', async () => {
    const user = userEvent.setup();
    render(<App />);

    // Click add button
    await user.click(screen.getByRole('button', { name: /añadir/i }));

    // Fill form
    await user.type(screen.getByLabelText(/nombre/i), 'Netflix');
    await user.type(screen.getByLabelText(/precio/i), '12.99');
    await user.selectOptions(screen.getByLabelText(/categoría/i), 'streaming');

    // Submit
    await user.click(screen.getByRole('button', { name: /guardar/i }));

    // Verify subscription appears
    await waitFor(() => {
      expect(screen.getByText('Netflix')).toBeInTheDocument();
    });

    // Verify in store
    expect(useSubscriptionStore.getState().subscriptions).toHaveLength(1);
  });

  it('calculates and displays total spending', async () => {
    // Add subscriptions directly to store
    useSubscriptionStore.setState({
      subscriptions: [
        createMockSubscription({ amount: 10, billingCycle: 'monthly' }),
        createMockSubscription({ amount: 20, billingCycle: 'monthly' }),
      ],
    });

    render(<App />);

    // Check total is displayed
    expect(screen.getByText(/30,00 €/)).toBeInTheDocument();
  });
});
```

### 4. Test Factories
```typescript
// src/test/factories.ts
import { Subscription, SubscriptionCategory } from '@/types';

let idCounter = 0;

export const createMockSubscription = (
  overrides: Partial<Subscription> = {}
): Subscription => ({
  id: `test-${++idCounter}`,
  name: 'Test Subscription',
  amount: 9.99,
  currency: 'EUR',
  billingCycle: 'monthly',
  category: 'other',
  nextPaymentDate: new Date(),
  isActive: true,
  createdAt: new Date(),
  ...overrides,
});

export const createMockSubscriptions = (count: number): Subscription[] =>
  Array.from({ length: count }, () => createMockSubscription());
```

## Comandos

```bash
# Ejecutar todos los tests
@test run

# Tests con cobertura
@test coverage

# Tests de un archivo
@test file src/components/SubscriptionCard.test.tsx

# Tests con watch
@test watch

# Generar test para componente
@test generate-component src/components/NewComponent.tsx

# Generar test para hook
@test generate-hook src/hooks/useNewHook.ts

# Verificar cobertura mínima
@test coverage-check
```

## Plantilla de Test

```markdown
## 🧪 Test Plan: [Feature/Component]

### Scope
[Qué se va a testear]

### Unit Tests
- [ ] Caso feliz: [descripción]
- [ ] Edge case: [descripción]
- [ ] Error handling: [descripción]

### Integration Tests
- [ ] Flujo completo: [descripción]

### Cobertura Esperada
- Statements: XX%
- Branches: XX%
- Functions: XX%
- Lines: XX%

### Mocks Necesarios
- [ ] [Mock 1]
- [ ] [Mock 2]
```

## Best Practices

### DO ✅
- Test comportamiento, no implementación
- Un assertion lógico por test
- Nombres descriptivos (it 'should...')
- Usar factories para datos de prueba
- Limpiar estado entre tests

### DON'T ❌
- Testear detalles de implementación
- Tests que dependen del orden
- Hardcodear datos de prueba
- Ignorar tests que fallan
- Tests sin assertions

## Cobertura Mínima

| Tipo | Umbral | Crítico |
|------|--------|---------|
| Stores | 90% | Sí |
| Hooks | 85% | Sí |
| Utils | 95% | Sí |
| Componentes UI | 70% | No |
| Componentes Layout | 50% | No |

## Integración con Otros Agentes

```yaml
triggers:
  - Después de @code-reviewer aprobar código
  - Antes de @refactorer modificar código
  - Cuando @debugger encuentra bug (test de regresión)

outputs:
  - Tests unitarios para nuevo código
  - Tests de regresión para bugs
  - Reporte de cobertura
```
