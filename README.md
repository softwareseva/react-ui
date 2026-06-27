```md
# SoftwareSeva React UI

Reusable React components for SoftwareSeva web apps, admin dashboards, and internal tools.

Built with:

- React
- TypeScript
- Tailwind CSS
- shadcn/ui conventions
- accessibility-first patterns

## Goals

- Reuse common interface patterns across projects
- Keep application repositories thinner
- Make forms, cards, layouts, tables, empty states, and flows consistent
- Preserve flexibility instead of creating a heavy locked component framework

## Suggested components

```text
components/
  layout/
    AppShell.tsx
    PageHeader.tsx
    SectionCard.tsx
  forms/
    FormSection.tsx
    FieldHelp.tsx
    SubmitBar.tsx
  data/
    DataTable.tsx
    EmptyState.tsx
    StatusBadge.tsx
  feedback/
    ErrorPanel.tsx
    LoadingState.tsx
    ConfirmDialog.tsx
```

## Installation

```bash
npm install @softwareseva/react-ui
```

## Usage

```tsx
import { PageHeader, SectionCard } from "@softwareseva/react-ui";

export function DashboardPage() {
  return (
    <main>
      <PageHeader title="Dashboard" description="Overview of recent activity" />
      <SectionCard title="Registrations">
        Content goes here
      </SectionCard>
    </main>
  );
}
```

## Development

```bash
npm install
npm run build
npm run typecheck
npm run test
```

## Component policy

A component belongs here if it is:

- independent of project-specific business logic
- useful in at least two projects
- accessible by default
- documented with examples
- stable enough to version

## License

MIT