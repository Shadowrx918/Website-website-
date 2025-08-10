GAMES FOLDER - Dynamic Game Loading System
==========================================

This folder contains game provider configurations. Each subfolder represents a game provider.

AUTOMATIC GAME DETECTION:
When you add a new folder here, it will automatically appear on the platform!

FOLDER STRUCTURE:
games/
├── jdb/           (JDB Gaming provider)
├── jilli/         (Jilli Games provider)  
├── jet/           (Jet Gaming provider)
└── your-provider/ (Add any new provider)

HOW TO ADD A NEW GAME PROVIDER:
1. Create a new folder with the provider name (e.g., "pragmatic")
2. Add a game.json file with this structure:

{
  "name": "Provider Display Name",
  "provider": "PROVIDER_CODE",
  "description": "Provider description", 
  "icon": "provider-icon.png",
  "banner": "provider-banner.png",
  "games": [
    {
      "id": "game-id",
      "name": "Game Name",
      "image": "game-image.png", 
      "url": "https://game-url.com/play"
    }
  ]
}

3. Refresh the platform to see your new provider!

EXISTING PROVIDERS:
- JDB: Premium slot games with amazing graphics
- Jilli: Exciting arcade and slot games  
- Jet: High-speed action games and slots

The platform will automatically scan all folders and load their game.json configurations.