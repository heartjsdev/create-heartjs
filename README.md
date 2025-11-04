# 🫰 create-heartjs

Create a new heartjs project with your favorite web development stack in seconds!

## What is heartjs?

heartjs is a curated collection of the best web development technologies:

- **Hono** - Ultra-fast web framework
- **Expo** - React Native with react-native-reusables
- **TanStack Router** - Type-safe routing with shadcn/ui
- **AI SDK** - Build AI-powered applications
- **Docker** - Optional database services (PostgreSQL, MongoDB, Redis, MySQL, MinIO)

## Usage

Create a new project with your preferred package manager:

```bash
# npm
npm create heartjs@latest

# yarn
yarn create heartjs

# pnpm
pnpm create heartjs@latest

# bun
bun create heartjs@latest
```

## Features

✨ **Interactive CLI** - Choose exactly what you need
🎯 **Multi-stack support** - API, mobile, and web in one project
📦 **Package manager agnostic** - Works with npm, yarn, pnpm, and bun
🐳 **Docker integration** - Optional database services setup
🎨 **Modern UI** - shadcn/ui for web, react-native-reusables for mobile
🤖 **AI-ready** - Optional AI SDK integration

## Project Structure

```
my-heartjs-app/
├── my-heartjs-app-api/      # Hono API (if selected)
├── my-heartjs-app-app/      # Expo App (if selected)
├── my-heartjs-app-web/      # Web App (if selected)
└── docker-compose.yml       # Docker services (if configured)
```

## What Gets Set Up?

### Hono API
- Fast, lightweight API server
- TypeScript support
- Optional AI SDK integration

### Expo App
- React Native with Expo
- react-native-reusables components
- Ready for iOS and Android

### Web App
- TanStack Router for type-safe routing
- Vite for blazing fast builds
- shadcn/ui components
- Tailwind CSS

### Docker Services
Choose from:
- PostgreSQL
- MongoDB
- Redis
- MySQL
- MinIO (S3-compatible storage)

## Example

```bash
$ npm create heartjs@latest

🫰 Welcome to heartjs!

? What is your project name? awesome-app
? What do you want to set up?
  ◉ Hono API
  ◉ Expo App
  ◉ Web App (TanStack Router + shadcn)
  ◉ AI SDK

🚀 Setting up your heartjs project...

✓ Hono API created at awesome-app-api
✓ Expo app created at awesome-app-app
✓ Web app created at awesome-app-web
✓ Docker Compose file created successfully

✨ Your heartjs project is ready!

Next steps:
  cd awesome-app
  cd awesome-app-api && npm run dev
  cd awesome-app-app && npm start
  cd awesome-app-web && npm run dev

🫰 Happy coding!
```

## Requirements

- Node.js 18 or higher
- Docker (optional, for database services)

## Tech Stack

### Supported Package Managers
- npm
- yarn
- pnpm
- bun

### Frameworks & Libraries
- [Hono](https://hono.dev/) - Web framework
- [Expo](https://expo.dev/) - React Native platform
- [TanStack Router](https://tanstack.com/router) - Type-safe routing
- [Vercel AI SDK](https://sdk.vercel.ai/) - AI integration
- [shadcn/ui](https://ui.shadcn.com/) - UI components for web
- [react-native-reusables](https://reactnativereusables.com/) - UI components for mobile

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT

## Author

Made with 🫰 by anirudhisonline

---

**Note**: This CLI tool respects your package manager choice and automatically uses the appropriate commands for npm, yarn, pnpm, or bun.
