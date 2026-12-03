# Macro Zone

A simple, fast mobile calorie tracker. Log what you eat, watch your daily total, and stay on top of your nutrition goals.

## Features

- Log meals and snacks with calorie counts in seconds
- Set a daily calorie goal and see your progress at a glance
- Organize entries by meal (breakfast, lunch, dinner, snacks)
- Browse your history day by day
- Edit or delete entries anytime
- Data saved on your device, so it works offline

## Tech Stack

- **Framework:** React Native with Expo
- **Language:** TypeScript
- **Navigation:** Expo Router (file-based routing)
- **State management:** React Context API
- **Storage:** AsyncStorage

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm or yarn
- Expo Go app on your phone, or an Android/iOS emulator

### Installation

1. Clone the repo

```bash
git clone https://github.com/Promisestay/macro-zone.git
cd macro-zone
```

2. Install dependencies

```bash
npm install
```

3. Start the development server

```bash
npx expo start
```

4. Run the app

- Scan the QR code with Expo Go (Android) or the Camera app (iOS)
- Or press `a` for an Android emulator, `i` for an iOS simulator

## Project Structure

```
.
├── app/            screens and routes (Expo Router)
├── components/     reusable UI components
├── context/        Context API providers and state
├── hooks/          custom hooks
├── types/          TypeScript types and interfaces
├── utils/          helper functions
├── constants/      colors, theme, config
├── assets/         images and fonts
└── README.md
```

## Usage

1. Open the app and set your daily calorie goal
2. Tap **Add** to log a meal with its name and calories
3. Check the home screen to see how much you have left for the day
4. Open **History** to review past days

## Roadmap

- [ ] Macro tracking (protein, carbs, fats)
- [ ] Food database search
- [ ] Barcode scanning
- [ ] Weekly and monthly progress charts
- [ ] Cloud sync and user accounts
- [ ] Meal reminders

## Contributing

Contributions are welcome.

1. Fork the project
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a pull request

## License

Distributed under the MIT License. See `LICENSE` for more information.

## Author

**Promise**
GitHub: [@Promisestay](https://github.com/Promisestay)
