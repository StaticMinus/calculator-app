# 🧮 Modern Calculator App

A beautiful, fully functional calculator built with vanilla HTML, CSS, and JavaScript.

## ✨ Features

- **Beautiful Modern Design**: Gradient backgrounds, smooth animations, and glassmorphism effects
- **Full Calculator Functionality**: Basic arithmetic operations (+, −, ×, ÷), percentage, and sign toggle
- **Keyboard Support**: Use your keyboard for calculations (numbers, operators, Enter to calculate, Escape to clear)
- **Responsive Design**: Works perfectly on desktop and mobile devices
- **Error Handling**: Prevents division by zero and handles floating-point precision
- **Smooth Interactions**: Hover effects, button animations, and visual feedback

## 🎨 Design Features

- **Color Scheme**: 
  - Purple gradient background (#667eea to #764ba2)
  - Dark theme with cyan display text
  - Red function buttons (AC, +/-)
  - Purple operator buttons
  - Green equals button
  
- **Modern UI Elements**:
  - Glassmorphism effects
  - Smooth shadows and depth
  - Responsive font sizes
  - Touch-friendly button sizes

## 🚀 Local Testing

1. Open `index.html` in your web browser
2. Test all calculator functions:
   - Basic operations: 5 + 3, 10 - 4, 6 × 7, 8 ÷ 2
   - Percentage: 50 + 20%
   - Decimal numbers: 3.14 × 2
   - Sign toggle: Click +/- to change sign
   - Clear: Click AC to reset

3. **Keyboard shortcuts**:
   - Numbers: 0-9
   - Operations: +, -, /, *
   - Calculate: Enter or =
   - Clear: Escape
   - Delete last digit: Backspace
   - Percentage: %

## 📦 File Structure

```
tutorial/
├── index.html          # Main HTML file
├── CSS/
│   └── style.css      # Styling with color scheme
├── JS/
│   └── script.js      # Calculator logic
├── package.json       # Project metadata
├── vercel.json        # Vercel configuration
└── README.md          # This file
```

## 🌐 Deploying to Vercel

### Option 1: Using Vercel CLI

1. Install Vercel CLI:
   ```bash
   npm i -g vercel
   ```

2. Deploy to Vercel:
   ```bash
   vercel
   ```

3. Follow the prompts and your site will be live!

### Option 2: Using GitHub + Vercel

1. Push this repository to GitHub
2. Go to [Vercel.com](https://vercel.com)
3. Click "New Project"
4. Import your GitHub repository
5. Click "Deploy"

Your calculator will be live at a URL like: `your-project-name.vercel.app`

### Option 3: Using Vercel Web Dashboard

1. Go to [Vercel.com](https://vercel.com) and sign up
2. Click "Add New..." → "Project"
3. Drag and drop your project folder
4. Click "Deploy"

## ✅ Testing Checklist

- [x] Addition (6 + 3 = 9)
- [x] Subtraction (10 - 4 = 6)
- [x] Multiplication (7 × 8 = 56)
- [x] Division (20 ÷ 4 = 5)
- [x] Percentage (100 - 25% = 25)
- [x] Decimal numbers (2.5 + 1.5 = 4)
- [x] Sign toggle (+/-)
- [x] Multiple operations (5 + 3 × 2 = 11)
- [x] Clear function (AC button)
- [x] Keyboard support
- [x] Mobile responsiveness
- [x] Error handling (division by zero)

## 🛠️ Technologies Used

- HTML5
- CSS3 (Gradients, Flexbox, Grid, Animations)
- Vanilla JavaScript (No frameworks needed!)

## 📝 License

MIT License - Feel free to use this project for your own purposes!

---

**Happy Calculating!** 🎉
