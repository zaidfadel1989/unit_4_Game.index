# Crystal Collector Game 💎

A fun and interactive web-based game where players use mystical crystals to match a target score through strategic addition!

## 🚀 Live Demo

Play the game here: [Crystal Collector Demo](https://zaidfadel89.github.io/unit-4-game.index/)

## 🎮 About the Game

Crystal Collector is a mathematical puzzle game where you're given a random target number at the start of each round. Four mysterious crystals are displayed, each hiding a secret value. Your mission is to click the crystals to add their values together and match the target score exactly. Be careful - if you go over the target, you lose the round!

## ✨ Features

- **🧮 Strategic Gameplay**: Plan your moves to match the target score exactly
- **🎲 Random Values**: Each crystal has a random value that changes every round
- **📊 Score Tracking**: Keep track of your wins and losses
- **🎨 Beautiful UI**: Colorful, responsive design with smooth animations
- **🔄 Dynamic Gameplay**: New challenge every round with randomized numbers
- **📱 Mobile Friendly**: Optimized for all device sizes
- **⚡ Fast & Lightweight**: Built with pure JavaScript for quick loading

## 🛠️ Technologies Used

- **HTML5** - Game structure and layout
- **CSS3** - Modern styling with Flexbox/Grid and animations
- **JavaScript (ES6+)** - Game logic and interactive functionality
- **GitHub Pages** - Reliable hosting platform

## 🎯 How to Play

1. **Start the Round**: You'll see a random target number between 19-120
2. **Discover Crystal Values**: Four crystals appear, each with a hidden value (1-12)
3. **Click Crystals**: Click on crystals to add their values to your total score
4. **Win Condition**: Match your total score exactly to the target number
5. **Lose Condition**: Exceed the target number
6. **New Round**: Win or lose, a new round starts with new random values

## 🏆 Game Strategy

- **Start Small**: Click lower-value crystals first to understand their values
- **Keep Track**: Remember which crystals have which values
- **Plan Ahead**: Calculate remaining points needed as you play
- **Risk Management**: Be cautious when approaching the target score

## 📥 Installation

To run the game locally:

1. **Clone the repository**
   ```bash
   git clone https://github.com/zaidfadel89/unit-4-game.index.git
   cd unit-4-game.index
   ```

2. **Open the game**
   ```bash
   # Direct file opening
   open index.html
   
   # Or use a local server
   python -m http.server 8000
   # Visit http://localhost:8000
   ```

3. **Start playing!**

## 🎨 Game Elements

### Target Score
- Randomly generated between 19-120 each round
- Displayed prominently at the top

### Crystals
- Four colorful crystals with random values (1-12)
- Values reset each round
- Visual feedback on click

### Scoring
- **Wins**: Successfully match the target score
- **Losses**: Exceed the target score
- **Current Total**: Running sum of crystal values

## 📁 Project Structure

```
unit-4-game.index/
├── index.html          # Main game interface
├── assets/
│   ├── css/
│   │   └── style.css   # Game styles and animations
│   ├── js/
│   │   └── game.js     # Game logic and functionality
│   └── images/
│       └── crystals/   # Crystal images and graphics
├── README.md           # Project documentation
└── .gitignore          # Git ignore rules
```

## 🔧 Customization

### Difficulty Settings
Modify the game difficulty by adjusting these values in the JavaScript:

```javascript
const gameConfig = {
  minTarget: 19,        // Minimum target score
  maxTarget: 120,       // Maximum target score
  minCrystalValue: 1,   // Minimum crystal value
  maxCrystalValue: 12   // Maximum crystal value
};
```

### Adding More Crystals
You can easily add more crystals by:
1. Adding new crystal elements in HTML
2. Updating the crystal initialization in JavaScript
3. Adjusting CSS for proper layout

### Styling Changes
Customize the appearance by modifying CSS variables:

```css
:root {
  --primary-color: #4a90e2;
  --win-color: #4caf50;
  --lose-color: #f44336;
  --crystal-size: 100px;
}
```

## 🚀 Deployment

The game is automatically deployed via GitHub Pages:

1. **Push changes to main branch**
   ```bash
   git add .
   git commit -m "Update game features"
   git push origin main
   ```

2. **GitHub Pages automatically updates**
3. **Live demo available at**: `https://zaidfadel89.github.io/unit-4-game.index/`

## 🎯 Learning Objectives

This game demonstrates several programming concepts:
- **Random Number Generation**
- **DOM Manipulation**
- **Event Handling**
- **Game State Management**
- **Conditional Logic**
- **Score Tracking**

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/enhancement`)
3. **Commit your changes** (`git commit -m 'Add new feature'`)
4. **Push to the branch** (`git push origin feature/enhancement`)
5. **Open a Pull Request**

### Suggested Enhancements
- Add sound effects
- Implement difficulty levels
- Create crystal animations
- Add power-ups or special crystals
- Include a high score system
- Add multiplayer functionality

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🐛 Bug Reports

Found a bug? Please [open an issue](https://github.com/zaidfadel89/unit-4-game.index/issues) with:
- Description of the issue
- Steps to reproduce
- Browser and OS information

## 📞 Contact & Support

- **Developer**: Zaid Fadel
- **GitHub**: [zaidfadel89](https://github.com/zaidfadel89)
- **Project Repository**: [https://github.com/zaidfadel89/unit-4-game.index](https://github.com/zaidfadel89/unit-4-game.index)
- **Live Demo**: [https://zaidfadel89.github.io/unit-4-game.index/](https://zaidfadel89.github.io/unit-4-game.index/)

## 🙏 Acknowledgments

- Inspired by mathematical puzzle games
- Thanks to all players and testers
- Built as a learning project for web development

---

⭐ **Love the Crystal Collector Game? Give it a star on GitHub to support future development!** ⭐

**Challenge your math skills and become a Crystal Collector master!** 💎✨
