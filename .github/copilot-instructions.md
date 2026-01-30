# AI Coding Guidelines for Taskbox Storybook Project

## Project Overview
This is a Storybook project for developing UI components of a "taskbox" application. It uses React 19 with TypeScript, Vite for building, and Storybook 10 for component documentation and testing.

## Architecture
- **Components**: Located in `src/stories/`, each with `.tsx`, `.css`, and `.stories.ts` files
- **App Structure**: `Page` component composes `Header` and `Button` components with user authentication state
- **Styling**: CSS modules imported directly in components, classes constructed via array join (e.g., `["storybook-button", `storybook-button--${size}`, mode].join(" ")`)
- **Data Flow**: Simple prop drilling for user state (login/logout), no global state management

## Key Patterns
- **Component Props**: Define TypeScript interfaces (e.g., `ButtonProps`, `HeaderProps`) with JSDoc comments for Storybook docs
- **Stories**: Use `Meta<typeof Component>` and `StoryObj<typeof meta>`, import `fn` from `storybook/test` for action spies
- **CSS Classes**: BEM-like naming (e.g., `storybook-button--primary`), size variants (`small`, `medium`, `large`)
- **Mocking**: MSW integrated for API mocking (run `npm run init-msw` if needed)

## Development Workflows
- **Component Development**: `npm run storybook` starts Storybook at http://localhost:6006
- **App Preview**: `npm run dev` runs Vite dev server for the full app
- **Testing**: Vitest runs Storybook stories as tests via `@storybook/addon-vitest`
- **Build**: `npm run build-storybook` for static Storybook site, `npm run build` for app

## Conventions
- Stories in `src/stories/` with `.stories.ts` extension
- Static assets in `public/`, referenced as `/vite.svg`
- TypeScript strict mode enabled, with separate configs for app (`tsconfig.app.json`) and Node (`tsconfig.node.json`)
- ESLint with React hooks and refresh plugins

## Examples
- Button component: `src/stories/Button.tsx` - primary/secondary variants with size props
- Page composition: `src/stories/Page.tsx` - demonstrates component integration with mock user state
- Story structure: `src/stories/Button.stories.ts` - exports Primary, Secondary, Large, Small stories</content>
<parameter name="filePath">d:\codebook\CD_2\storybook\taskbox\.github\copilot-instructions.md