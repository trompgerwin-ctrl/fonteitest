# Fonteitest

## Setup Instructions

### Monorepo Structure
- **apps/mobile**: Expo React Native TypeScript Application
- **apps/api**: Node/Express TypeScript Application
- **packages/shared**: Shared Types Package

### Getting Started
1. Clone the repository.
2. Install dependencies using `pnpm install`.
3. Run the mobile app:
   ```bash
   cd apps/mobile
   pnpm start
   ```
4. Run the API:
   ```bash
   cd apps/api
   pnpm start
   ```

### Development Scripts
- `pnpm dev`: Start both apps in development mode.
- `pnpm lint`: Lint the codebase.
- `pnpm typecheck`: Run TypeScript type checks.
