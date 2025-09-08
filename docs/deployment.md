# Deployment

## Platforms

- Windows (MSIX installer)
- macOS (App bundle)
- Android (APK/AAB)
- iOS (IPA/TestFlight)
- Web (Static hosting)

## Steps

1. Build the app for the target platform:
   - Windows/macOS: `dotnet publish -c Release`
   - Android/iOS: Use Visual Studio publish tools
   - Web: `dotnet publish -c Release -f:net8.0-ios / -f:net8.0-android / -f:net8.0-maccatalyst`
2. Package the output as per platform requirements
3. Distribute via app stores or direct download
4. For web, deploy `/wwwroot/dist` to static hosting (Azure, Netlify, Vercel, etc.)

## Environment Variables

- Use environment-specific configs for API endpoints, keys, etc.

## Monitoring

- Integrate with App Center, Sentry, or similar for crash/error reporting

## Updates

- Use in-app update mechanisms or store updates
