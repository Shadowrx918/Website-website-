# Firebase Setup Guide for Jalwa.game

## Step 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add project"
3. Enter project name: `jalwa-game-platform`
4. Enable Google Analytics (optional)
5. Create project

## Step 2: Enable Required Services

### Firestore Database
1. Go to "Firestore Database" in left sidebar
2. Click "Create database"
3. Choose "Start in test mode" (for development)
4. Select your region
5. Click "Done"

### Firebase Storage
1. Go to "Storage" in left sidebar
2. Click "Get started"
3. Review security rules (keep default for now)
4. Select your region
5. Click "Done"

### Authentication (Optional)
1. Go to "Authentication" in left sidebar
2. Click "Get started"
3. Go to "Sign-in method" tab
4. Enable desired providers (Google, Email/Password, etc.)

## Step 3: Get Configuration

1. Go to Project Settings (gear icon)
2. Scroll down to "Your apps"
3. Click "Web" icon (</>) to add web app
4. Enter app nickname: `jalwa-game-web`
5. Check "Firebase Hosting" (optional)
6. Click "Register app"
7. Copy the configuration object

## Step 4: Update jalwa-game.html

Replace the Firebase configuration in `jalwa-game.html`:

```javascript
const firebaseConfig = {
    apiKey: "your-actual-api-key",
    authDomain: "your-project.firebaseapp.com",
    projectId: "your-project-id",
    storageBucket: "your-project.appspot.com",
    messagingSenderId: "123456789",
    appId: "your-app-id"
};
```

## Step 5: Set Up Firestore Security Rules

Go to Firestore Database > Rules and update:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Allow read access to games
    match /games/{gameId} {
      allow read: if true;
      allow write: if request.auth != null; // Only authenticated users can write
    }
    
    // Allow read/write access to test collection
    match /test/{document} {
      allow read, write: if true;
    }
  }
}
```

## Step 6: Set Up Storage Security Rules

Go to Storage > Rules and update:

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null; // Only authenticated users can upload
    }
  }
}
```

## Step 7: Test the Platform

1. Open `jalwa-game.html` in a web browser
2. Click "Admin Panel"
3. Click "Test Connection" to verify Firebase setup
4. Try uploading images to PNG/Banner folders
5. Add a new game provider and game

## For InfinityFree Hosting

1. Upload all files to your InfinityFree public_html folder
2. Make sure folder structure is preserved:
   ```
   public_html/
   ├── jalwa-game.html
   ├── PNG/
   ├── Banner/
   └── games/
       ├── jdb/
       ├── jilli/
       └── jet/
   ```
3. Access via your domain: `yourdomain.com/jalwa-game.html`

## Troubleshooting

- **CORS Issues**: Firebase should handle CORS automatically
- **Connection Failed**: Check if API keys are correct
- **Upload Issues**: Verify Storage is enabled and rules allow writes
- **Game Loading**: Check browser console for errors

## Security Notes

- For production, enable Firebase Authentication
- Update security rules to require authentication for writes
- Consider rate limiting and quota management
- Regularly backup your Firestore data