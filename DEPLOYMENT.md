# 🚀 Deploying PocketBase to Railway

## Step 1: Create Railway Project

1. Go to [Railway.app](https://railway.app)
2. Click "New Project"
3. Select "Deploy from GitHub repo"
4. Connect your GitHub account
5. Select this repository

## Step 2: Configure Environment Variables

Add these environment variables in Railway:

```
PORT=8080
```

## Step 3: Deploy

1. Railway will automatically detect the Dockerfile
2. Click "Deploy" to start the deployment
3. Wait for the build to complete

## Step 4: Access PocketBase

1. Once deployed, Railway will provide a URL
2. Access the admin panel at: `https://your-app.railway.app/_/`
3. Create your first admin account

## Step 5: Set Up Collections

### Option A: Manual Setup (Recommended)

1. Go to the admin panel
2. Create these collections:
   - **heroes** (name, role, image)
   - **teams** (name, logo, players_data)
   - **matches** (match_date, winner, team_id, etc.)
   - **players** (name, role, photo, team_id)
   - **player_stats** (player_name, hero_name, stats)

### Option B: Use Migration Script

1. Update the URL in `migrate-data.js`
2. Run: `npm install && npm run migrate`

## Step 6: Import Your Data

1. Export data from your Laravel database
2. Import into PocketBase collections
3. Upload hero images to the heroes collection

## Step 7: Update Frontend

Update your frontend to use PocketBase API:

```javascript
// Example API calls
const pb = new PocketBase('https://your-app.railway.app');

// Get heroes
const heroes = await pb.collection('heroes').getList();

// Get teams
const teams = await pb.collection('teams').getList();

// Create a match
const match = await pb.collection('matches').create({
  match_date: '2025-01-15',
  winner: 'Team Blue',
  team_id: 'team_id_here'
});
```

## API Endpoints

- `GET /api/collections/heroes/records` - Get all heroes
- `POST /api/collections/heroes/records` - Create hero
- `GET /api/collections/teams/records` - Get all teams
- `POST /api/collections/teams/records` - Create team
- `GET /api/collections/matches/records` - Get all matches
- `POST /api/collections/matches/records` - Create match

## File Uploads

PocketBase handles file uploads automatically:
- Hero images: `/api/files/heroes/{record_id}/{filename}`
- Team logos: `/api/files/teams/{record_id}/{filename}`
- Player photos: `/api/files/players/{record_id}/{filename}` 