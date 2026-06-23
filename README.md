# Study Spot Finder 📍

A website for university students to locate study spots with the facilities they require. Find quiet corners, well-lit spaces, and areas with all the amenities you need for productive studying.

## Features

- **Interactive Map** - Browse study spots on an interactive map to see exact locations
- **Facility Filters** - Filter by WiFi, quiet areas, power outlets, seating, food/drinks, group study spaces, libraries, and more
- **Community Reviews** - Read ratings and reviews from other students
- **Real-time Capacity** - See how crowded a study spot is
- **Mobile-First Design** - Perfect for finding study spots on the go
- **Smart Search** - Find spots that match your specific needs

## Tech Stack

- **Framework**: Next.js 14 with App Router
- **Frontend**: React 18 with TypeScript
- **Styling**: Tailwind CSS
- **Maps**: Leaflet + React Leaflet (ready for integration)
- **State Management**: Zustand
- **HTTP Client**: Axios

## Project Structure

```
study-spot-finder/
├── app/                      # Next.js app directory
│   ├── page.tsx             # Home page with filter selection
│   ├── layout.tsx           # Root layout
│   ├── globals.css          # Global styles
│   ├── finder/              # Study spot finder page
│   └── about/               # About page
├── components/              # Reusable React components
│   ├── StudySpotMap.tsx    # Map component (placeholder)
│   └── StudySpotList.tsx   # Study spot list component
├── lib/                     # Utility functions (to be created)
├── types/                   # TypeScript type definitions (to be created)
├── public/                  # Static assets (to be created)
├── package.json            # Dependencies
├── tsconfig.json           # TypeScript configuration
├── tailwind.config.js      # Tailwind CSS configuration
├── next.config.js          # Next.js configuration
└── .env.example            # Environment variables template
```

## Getting Started

### Prerequisites
- Node.js 18+ and npm/yarn installed

### Installation

1. Clone the repository:
```bash
git clone https://github.com/ehire1981-coder/glowing-octo-couscous.git
cd glowing-octo-couscous
```

2. Install dependencies:
```bash
npm install
```

3. Copy environment variables:
```bash
cp .env.example .env.local
```

4. Update `.env.local` with your configuration:
```bash
NEXT_PUBLIC_API_URL=http://localhost:3000/api
NEXT_PUBLIC_MAPBOX_TOKEN=your_token_here
```

### Running Locally

Start the development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
npm start
```

## Pages

- **Home** (`/`) - Landing page with facility filters and quick access to study spot finder
- **Finder** (`/finder`) - Main page with interactive map and study spot list
- **About** (`/about`) - Information about the project

## Components

### StudySpotMap
Displays an interactive map of study spots (placeholder for Leaflet integration).

### StudySpotList
Shows a list of study spots with ratings, facilities, capacity, and distance.

## API Routes (To Be Implemented)

Future API endpoints for the backend:
- `GET /api/spots` - Get all study spots
- `GET /api/spots/:id` - Get specific study spot details
- `GET /api/spots/filter` - Filter spots by facilities
- `POST /api/reviews` - Add a review
- `GET /api/reviews/:spotId` - Get reviews for a spot

## Database Schema (To Be Implemented)

### StudySpots
- id (UUID)
- name (string)
- description (text)
- location (coordinates)
- facilities (array)
- capacity (number)
- hours (string)
- rating (float)
- university (string)

### Reviews
- id (UUID)
- spotId (UUID)
- rating (1-5)
- comment (text)
- author (string)
- createdAt (timestamp)

### Facilities
- id
- spotId
- facilityType (wifi, outlets, etc.)

## Next Steps

1. **Database Setup** - Choose and configure a database (PostgreSQL recommended)
2. **API Development** - Build backend endpoints using Next.js API routes
3. **Map Integration** - Set up Leaflet or Mapbox for interactive maps
4. **Authentication** - Add user accounts and review management
5. **Admin Panel** - Create interface for managing study spots
6. **Deployment** - Deploy to Vercel or your hosting provider

## Contributing

1. Create a new branch for your feature
2. Make your changes
3. Test thoroughly
4. Submit a pull request

## License

This project is open source and available under the MIT License.

## Support

For questions or issues, please open an issue on GitHub.

---

Built with ❤️ to help students find the perfect study spot.
