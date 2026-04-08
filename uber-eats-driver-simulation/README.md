<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Uber Eats Driver Simulation

A realistic Uber Eats driver app simulation built with React, TypeScript, and Vite.

## Features

### 🚗 Enhanced Uber Features
- **Real-time Location Tracking**: Enhanced geolocation with movement simulation
- **Comprehensive Trip History**: Full filtering and detailed views
- **Customer Ratings System**: Display and track customer feedback
- **Dynamic Surge Pricing**: Area-based multipliers with timers
- **Quest System**: Multiple quest types with rewards
- **Delivery Instructions**: Customer-specific delivery notes
- **Customer Communication**: In-app calling and messaging
- **Enhanced Analytics**: Detailed earnings and trip statistics
- **Realistic Face Recognition**: Multi-stage verification with progress tracking

### 📱 Responsive Design
- Mobile-first design using Tailwind CSS
- Adaptive layouts for all screen sizes
- Touch-optimized interactions
- Proper viewport handling

### 🎨 UI/UX Features
- Modern, clean interface matching Uber's design language
- Smooth animations and transitions
- Dark/light theme support
- Interactive maps and navigation
- Real-time notifications

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Backend**: Firebase (optional)

## Deployment

### Deploy to Vercel

1. **Install Vercel CLI** (if not already installed):
   ```bash
   npm i -g vercel
   ```

2. **Login to Vercel**:
   ```bash
   vercel login
   ```

3. **Deploy the app**:
   ```bash
   vercel --prod
   ```

### Alternative: GitHub Integration

1. Push your code to GitHub
2. Connect your GitHub repository to Vercel
3. Vercel will automatically deploy on push

## Project Structure

```
uber-eats-driver-simulation/
├── src/
│   ├── App.tsx          # Main app component
│   ├── types.ts          # TypeScript interfaces
│   ├── firebase.ts        # Firebase configuration
│   └── index.css         # Global styles
├── public/
│   └── index.html        # HTML template
├── package.json          # Dependencies and scripts
├── vercel.json          # Vercel configuration
└── README.md            # This file
```

## Getting Started

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start development server:
   ```bash
   npm run dev
   ```
4. Open http://localhost:3000

## Build

```bash
npm run build
```

The build output will be in the `dist` directory, ready for deployment.

## Environment Variables

Create a `.env` file for Firebase configuration:

```
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

MIT License - feel free to use this project for learning or commercial purposes.
