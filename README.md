# PetPocket

PetPocket is an iOS app that helps pet owners hand over everything a pet sitter needs to know. Owners record their pet's food, waste, care and emergency information, then share it with a sitter through a 6-digit collaboration code. If something is unclear, the sitter can ask the owner about it in the app.

Built by Team Mycelium for Challenge 3 at the Apple Developer Academy.

## Features

- **Pet profiles:** add a pet with name, species, gender, age and photo, and see every pet you care for in one list.
- **Shared access:** owners generate a 6-digit code. A sitter enters it to join that pet's profile, and owners can manage who has access.
- **Care information by category:**
  - **Food:** meal schedule, portions and critical dietary restrictions.
  - **Waste:** waste routine and special notes.
  - **Care:** daily care routines.
  - **Emergency:** emergency contacts and trusted vet clinics on a map.
- **Photos and videos:** routine cards can show photos and videos, for example of a pet's bowl setup.
- **Clarify & Ask:** a sitter swipes on a routine card to ask the owner a question. Each question becomes its own thread, which can be marked resolved once answered.
- **Accounts:** sign up and log in with email and password.

## Tech stack

| Area | Tools |
| --- | --- |
| UI | SwiftUI |
| Backend, auth and database | [Supabase](https://supabase.com) via `supabase-swift` |
| Maps | MapKit |
| Media | PhotosUI, AVKit |

## Getting started

### Requirements

- Xcode 26 or later
- An iOS 26.3+ simulator or device
- A Supabase project with the app's tables (`pets`, `profiles`, `access_codes`, `feeding_meals`, `dietary_restrictions`, `care_items`, `emergency_contacts`, `vet_clinics`, plus the Clarify threads and messages)

### Setup

1. Clone the repository.

   ```bash
   git clone https://github.com/ADA-CH3-Mycelium/PetPocketApp.git
   ```

2. Copy `PetPocket/Secrets.example.plist` to `PetPocket/Secrets.plist`. `Secrets.plist` is gitignored.
3. In `Secrets.plist`, set `SUPABASE_URL` and `SUPABASE_ANON_KEY` to your Supabase project's values.
4. Open `PetPocket.xcodeproj` in Xcode, choose a simulator and press Run.

The anon key is a public client key. Data is protected by row-level security in Supabase, not by keeping this key secret.

## Project structure

```
PetPocket/
├── ComponentStyles/   Reusable UI components: buttons, text fields, cards, media views
├── Features/          Feature modules: Auth, Clarify, Pet Lists, Pet Waste & Special Notes
├── Models/            Pet profile and shared data models
├── Supabase/          Database models, repository and store
└── Views/             Screens: dashboard, pet list, category views, manage access, Clarify
```

## Team

| Member | Focus |
| --- | --- |
| [cheishaamanda](https://github.com/cheishaamanda) | Login and sign-up screens, Manage Access and Generate Code pages, Food, Waste and Care views, shared UI components |
| [efilonaru](https://github.com/efilonaru) | Supabase auth and configuration, pet access codes, pet data fetching, pet profile, video playback |
| [MichelPT](https://github.com/MichelPT) | Project setup, pet list and code input, navigation between features |
| [Pafras](https://github.com/Pafras) | Clarify feature, Pet Waste & Special Notes, Supabase integration for each category |
| [sams4m](https://github.com/sams4m) | Visual design and color scheme, dashboard, pet list, routine and alert cards |
| [sappawrdn](https://github.com/sappawrdn) | Emergency view with MapKit, Clarify models and view model, category tabs |
