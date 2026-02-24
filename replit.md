# AI-Based Event Management System

## Overview
A full-stack event management platform that uses AI to generate decoration images and matches events with suitable vendors based on inventory requirements.

## Current State
✅ **FULLY OPERATIONAL** - The application is running and ready to use

## Tech Stack
- **Frontend**: React with TypeScript, Shadcn UI components, React Hook Form, Framer Motion
- **Backend**: Node.js with Express
- **Database**: PostgreSQL (Replit built-in)
- **AI Integration**: Gemini AI via Replit AI Integrations (gemini-2.5-flash-image for image generation)

## Features

### Event Planning Form
Users can input:
- Event Type: Wedding, Birthday, Corporate
- Location Type: Hall, Room, Open Air
- Location Size: In square feet
- Guest Count: Number of guests
- Theme: Royal, Floral, Mehndi, Minimal

### Smart Calculations
The backend automatically calculates required items:
- **Chairs**: Equal to guest count
- **Tables**: Guest count ÷ 5 (rounded up)
- **Stage**: Required for Wedding and Corporate events
- **Lights**: 1 light per 50 sq ft of location size

### AI-Generated Decoration Images
- Converts user inputs into descriptive prompts
- Generates realistic event decoration images using Gemini AI
- Shows visual concept of the planned event

### Vendor Matching System
- Compares requirements with vendor inventory
- Shows which vendors can fulfill complete requirements
- Displays partial fulfillment information if no vendor can meet full needs
- 5 sample vendors seeded in database with varied inventory

### WhatsApp Integration
- Direct "Contact Vendor" button
- Pre-filled message with all event details
- Opens WhatsApp web/app with vendor's phone number

## Database Schema

### Vendors Table
```typescript
{
  id: varchar (UUID)
  name: text
  phone: text
  chairsAvailable: integer
  tablesAvailable: integer
  stageAvailable: boolean
  lightsAvailable: integer
}
```

## Sample Vendors
1. **Premium Events Co** - Large inventory (500 chairs, 100 tables, stage, 150 lights)
2. **Elite Decorators** - Medium inventory (300 chairs, 60 tables, stage, 100 lights)
3. **Budget Party Planners** - Small inventory (150 chairs, 30 tables, no stage, 50 lights)
4. **Luxury Events Studio** - Premium inventory (800 chairs, 150 tables, stage, 200 lights)
5. **Classic Celebrations** - Standard inventory (400 chairs, 80 tables, stage, 120 lights)

## API Endpoints

### POST /api/events/plan
Plans an event based on user inputs.
- **Input**: Event details (type, location, size, guests, theme)
- **Output**: Required items, vendor matches, best match, AI-generated image

### GET /api/vendors
Lists all available vendors with their inventory.

## Architecture

### Frontend Pages
- **Home**: Main event planning interface with form and results
- **Vendors**: View all available vendors and their inventory

### Key Components
- `EventForm`: Validated form using React Hook Form + Zod
- `PlanResults`: Displays required items, vendor suggestions, and generated image
- `Navbar`: Navigation with theme toggle

### Backend Structure
- `server/routes.ts`: API endpoints, calculation logic, vendor evaluation
- `server/storage.ts`: Database operations for vendors
- `server/db.ts`: PostgreSQL connection via Drizzle ORM
- `server/replit_integrations/image/`: Gemini AI image generation

## Recent Changes (Feb 24, 2026)
- Initial project setup with full-stack architecture
- Integrated Gemini AI for decoration image generation
- Implemented vendor matching algorithm
- Seeded database with 5 diverse vendor profiles
- Created responsive UI with elegant Playfair Display + Plus Jakarta Sans fonts
- Added WhatsApp contact integration

## Notes
- Uses Replit AI Integrations for Gemini access (no API key required, charged to Replit credits)
- Image generation may take 5-10 seconds depending on complexity
- All vendors use Indian phone format (91 prefix for WhatsApp)
