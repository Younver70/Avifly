# 🛩️ Avifly - Aviator Prediction & Money Management

A fun and interactive aviator game app where you can deposit and withdraw money while viewing AI-powered flight predictions!

## Features

### 💰 Money Management
- **Deposit**: Add funds to your account
- **Withdraw**: Remove funds from your account
- **Transaction History**: Track all your deposits and withdrawals
- **Real-time Balance**: See your current balance at a glance

### 🔮 Flight Predictions
- **Generate Predictions**: Get AI-powered predictions for upcoming flights
- **Prediction Details**:
  - Target multiplier (how high the plane will fly)
  - Crash point (where the flight might crash)
  - Confidence score (how reliable the prediction is)

### 🚀 Live Flight Simulation
- **Active Flights**: Watch real-time flight simulations based on predictions
- **Dynamic Multiplier**: See the multiplier increase as the plane climbs
- **Crash Detection**: Experience the thrill when flights crash
- **Success Tracking**: Celebrate successful flights that reach their target

## How to Use

1. **Start by Depositing Money**
   - Enter an amount in the "Amount" field
   - Click "💰 Deposit" to add funds to your account

2. **Generate a Prediction**
   - Click "🔮 Generate Prediction" to get a new flight prediction
   - View the predicted multiplier and crash point

3. **Use a Prediction**
   - Click "Use Prediction" on any prediction card
   - Watch the live flight simulation in the "Live Flight Status" section
   - The plane will either reach the target multiplier or crash

4. **Withdraw Your Winnings**
   - Enter an amount you want to withdraw
   - Click "🏦 Withdraw" to cash out

## Features Breakdown

### Account Section
- Real-time balance display
- Visual representation of your funds

### Transaction Management
- Instant deposits and withdrawals
- Transaction history showing type, amount, and timestamp
- Recent transactions list (last 10 shown)

### Predictions Panel
- Generate unlimited predictions
- View prediction confidence levels
- Track multiple predictions simultaneously
- Clear all predictions with one click

### Flight Status
- Real-time flight simulation with visual progress bar
- Multiplier display during flight
- Success or crash notifications
- Flight duration tracking

## Data Persistence

All your data is saved locally in your browser using localStorage:
- Account balance
- Transaction history
- Predictions
- Flight status

Your data persists even after closing and reopening the app!

## Technical Details

- **Built with**: HTML5, CSS3, JavaScript (Vanilla)
- **Storage**: Browser localStorage
- **No Backend Required**: Runs entirely in your browser
- **Responsive**: Works on desktop and mobile devices

## Game Rules

1. You must have a balance to generate predictions
2. Withdrawal amount cannot exceed your current balance
3. Each flight lasts 5 seconds
4. Flights can crash randomly at any multiplier above the starting point
5. Successfully reaching the target multiplier is a win

## ⚠️ Disclaimer

This is a prediction tool for entertainment purposes only. The predictions are randomly generated and should not be used for actual gambling or financial decisions. Please play responsibly!

## File Structure

```
Avifly/
├── index.html      # Main HTML structure
├── styles.css      # Styling and layout
├── script.js       # Application logic and state management
└── README.md       # This file
```

## Future Enhancements

- [ ] User authentication
- [ ] Multiplayer features
- [ ] Real-time flight data integration
- [ ] Leaderboards
- [ ] Advanced prediction algorithms
- [ ] Mobile app version

## Getting Started

1. Clone or download this repository
2. Open `index.html` in your web browser
3. Start depositing money and making predictions!

---

**Enjoy your flights! May your multipliers be high and your crashes be few! 🚀**
