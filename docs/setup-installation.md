# Setup & Installation

## Prerequisites

- Visual Studio 2022 or later (with .NET MAUI workload)
- .NET 8 SDK or later
- Node.js (v18+ recommended)
- npm or yarn

## 1. Clone the Repository

```sh
git clone <your-repo-url>
cd TODOs
```

## 2. Install .NET Dependencies

```sh
dotnet restore
```

## 3. Install Frontend Dependencies

```sh
cd wwwroot
npm install
```

## 4. Build Tailwind CSS

```sh
npm run build:css
```

## 5. Run the App

- For Windows/macOS:
  ```sh
  dotnet build
  dotnet run
  ```
- For Android/iOS:
  Use Visual Studio device emulator or physical device.

## 6. Configuration

- Update `appsettings.json` for API endpoints, authentication, etc.
- Set up environment variables as needed.

## 7. Troubleshooting

- Ensure all prerequisites are installed
- Check for platform-specific issues in `/Platforms`
- Review logs and error messages
