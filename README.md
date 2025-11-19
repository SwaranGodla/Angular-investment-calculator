# Investment Calculator

A modern Angular application for calculating investment returns over time. This application helps users visualize how their investments grow with compound interest and annual contributions.

## Features

- **Investment Calculation**: Calculate investment returns based on:
  - Initial investment amount
  - Annual investment contributions
  - Expected return rate (percentage)
  - Investment duration (years)

- **Year-by-Year Results**: View detailed breakdown including:
  - Year number
  - Interest earned per year
  - Value at end of each year
  - Total interest accumulated
  - Total amount invested

- **Modern UI**: Clean and intuitive user interface with responsive design
- **Real-time Calculations**: Instant results as you input values

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (version 18.x or higher recommended)
  - Download from [nodejs.org](https://nodejs.org/)
  - Verify installation: `node --version`

- **npm** (comes with Node.js)
  - Verify installation: `npm --version`

- **Angular CLI** (version 18.0.0 or higher)
  - Install globally: `npm install -g @angular/cli`
  - Verify installation: `ng version`

## Installation

1. **Clone the repository** (if applicable) or navigate to the project directory:
   ```bash
   cd investment-calculater
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```
   This will install all required packages listed in `package.json`.

## Running the Application

### Development Server

To start the development server:

```bash
npm start
```

Or using Angular CLI directly:

```bash
ng serve
```

The application will be available at:
- **URL**: `http://localhost:4200/`
- The app will automatically reload when you make changes to source files

### Running with Custom Port

To run on a different port:

```bash
ng serve --port 4201
```

### Running in Production Mode

To run the development server with production optimizations:

```bash
ng serve --configuration production
```

## Building the Application

### Development Build

```bash
npm run build
```

Or:

```bash
ng build
```

Build artifacts will be stored in the `dist/essentials-practice/` directory.

### Production Build

```bash
ng build --configuration production
```

This creates an optimized production build with:
- Minified code
- Tree-shaking
- AOT (Ahead-of-Time) compilation
- Output hashing for cache busting

### Watch Mode

To build and watch for changes:

```bash
npm run watch
```

Or:

```bash
ng build --watch --configuration development
```

## Testing

### Unit Tests

Run unit tests using Karma:

```bash
npm test
```

Or:

```bash
ng test
```

This will:
- Launch the test runner in watch mode
- Execute tests in Chrome browser
- Show code coverage reports

### Running Tests Once

To run tests once without watch mode:

```bash
ng test --watch=false
```

## Project Structure

```
investment-calculater/
├── public/                          # Static assets
│   ├── favicon.ico
│   └── investment-calculator-logo.png
├── src/
│   ├── app/
│   │   ├── header/                  # Header component
│   │   │   ├── header.component.ts
│   │   │   ├── header.component.html
│   │   │   └── header.component.css
│   │   ├── user-input/              # User input form component
│   │   │   ├── user-input.component.ts
│   │   │   ├── user-input.component.html
│   │   │   └── user-input.component.css
│   │   ├── investment-results/      # Results display component
│   │   │   ├── investment-results.component.ts
│   │   │   ├── investment-results.component.html
│   │   │   └── investment-results.component.css
│   │   ├── app.component.ts         # Root component
│   │   ├── app.component.html       # Root template
│   │   └── investment-input.model.ts # Investment input model
│   ├── index.html                   # Main HTML file
│   ├── main.ts                      # Application entry point
│   └── styles.css                   # Global styles
├── angular.json                     # Angular CLI configuration
├── package.json                     # Project dependencies and scripts
├── tsconfig.json                    # TypeScript configuration
└── README.md                        # This file
```

## Technologies Used

- **Angular 18**: Frontend framework
- **TypeScript**: Programming language
- **RxJS**: Reactive programming library
- **Angular Forms**: Form handling
- **Karma & Jasmine**: Testing framework

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Start the development server |
| `npm run build` | Build the project for production |
| `npm run watch` | Build and watch for changes |
| `npm test` | Run unit tests |

## Code Scaffolding

Angular CLI provides powerful code generation tools:

### Generate a Component
```bash
ng generate component component-name
```
Or shorthand:
```bash
ng g c component-name
```

### Generate Other Artifacts
```bash
ng generate directive|pipe|service|class|guard|interface|enum|module
```

## Troubleshooting

### Port Already in Use

If port 4200 is already in use:
```bash
ng serve --port 4201
```

### Node Modules Issues

If you encounter dependency issues:
```bash
rm -rf node_modules package-lock.json
npm install
```

### Angular CLI Not Found

If `ng` command is not recognized:
```bash
npm install -g @angular/cli
```

## Browser Support

This application supports all modern browsers:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Further Help

- **Angular CLI Documentation**: [Angular CLI Overview](https://angular.io/cli)
- **Angular Documentation**: [angular.io](https://angular.io)
- **Angular CLI Help**: Run `ng help` in the terminal

## License

This project is private and for practice purposes.

---

**Note**: This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 18.0.0.
