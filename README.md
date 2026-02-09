# Smart Towing Assistant (YolNet)

AI-powered logistics and roadside assistance platform for Turkey.

## Overview

YolNet is an intelligent platform that connects cargo owners with carriers using a **sealed bid system**. No fixed prices - the market determines the rates. Empty-return trucks can offer lower prices, creating a win-win for both parties.

## Key Features

- **Sealed Bid System**: Carriers submit private bids - no one sees competitor prices
- **Free Market Pricing**: Prices determined by supply and demand
- **4 Service Categories**: Cargo Transport, Towing, Roadside Assistance, Crane Services
- **AI-Powered Matching**: Smart algorithms to match requests with nearest available providers
- **Real-time GPS Tracking**: Live location tracking for emergency services

## Service Categories

| Category | Description |
|----------|-------------|
| Cargo Transport | Trucks, trailers for freight shipping |
| Towing (Rescue) | Emergency vehicle recovery and towing |
| Roadside Assistance | Tire change, battery jump, fuel delivery, locksmith |
| Crane Services | Heavy lifting, construction, special transport |

## How It Works

1. **Customer** posts a request (cargo details, location, requirements)
2. **Carriers** see the listing and submit **private bids**
3. **No one** can see other bids - sealed auction system
4. **Customer** compares offers and selects the best one
5. **Both parties** benefit - carrier gets work, customer gets best price

## Tech Stack

| Layer | Technology |
|-------|------------|
| iOS | Swift + SwiftUI |
| Android | Kotlin + Jetpack |
| Web Admin | React + TypeScript |
| Backend | NestJS (Node.js) |
| Database | PostgreSQL + PostGIS |
| Cache | Redis |
| Maps | Google Maps / Mapbox |
| Push Notifications | Firebase (FCM) |

## Architecture

```
Mobile Apps (iOS/Android) + Web Panel
            |
      API Gateway (Kong/Nginx)
            |
    Microservices Layer
    - User Service
    - Listing Service
    - Bid Service
    - Chat Service
    - Location Service
    - Notification Service
    - Payment Service
    - Rating Service
            |
    Data Layer (PostgreSQL + Redis + S3)
```

## Documentation

- [Technical Documentation (PDF)](./YolNet_Platform_v2.pdf)

## License

Proprietary - All rights reserved.

## Contact

info@yolnet.com.tr
