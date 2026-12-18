# AestheticNotion.io - Free Notion Widget Creator

A modern, user-friendly web app for creating beautiful, customizable widgets that can be embedded directly into Notion pages. Built with Next.js, TypeScript and Tailwind CSS.

## Features

### Widget Types

- **Clock Widget**
  - Digital (12h/24h) or analog display
  - Time zone support for major cities worldwide
  - Optional seconds display
  - Live preview with real-time updates

- **Weather Widget**
  - Current weather display
  - Celsius or Fahrenheit units
  - Today-only or 3-day forecast options
  - City-based weather information

- **Countdown Widget**
  - Custom event name and date
  - Real-time countdown timer
  - Days, hours, minutes and seconds
  - Event date display

### Customization Options

- **Colors**
  - Custom background color
  - Transparent background option
  - Custom text color
  - Color picker with hex input

- **Typography**
  - Sans-serif (default)
  - Serif
  - Monospace

- **Layout**
  - Small, medium or large padding
  - Responsive design
  - Mobile-friendly interface

## Tech Stack

- **Framework:** Next.js 15.2.4
- **Language:** TypeScript
- **Styling:** Tailwind CSS 4.1.9
- **UI Components:** Radix UI
- **Deployment:** Vercel-ready
- **Analytics:** Vercel Analytics

## Getting Started

### Requirements

- Node.js 18 or later
- pnpm (recommended) or npm

### Installation

1. Clone the repository:
```bash
git clone https://github.com/cumakaradash/aestheticnotion.git
cd aestheticnotion
```

2. Install dependencies:
```bash
pnpm install
# or
npm install
```

3. Run the development server:
```bash
pnpm dev
# or
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Building for Production

```bash
pnpm build
pnpm start
```

## How to Use

1. **Choose a Widget Type:** Pick a Clock, Weather or Countdown widget
2. **Customize:** Configure settings such as time zone, colors, fonts and layout
3. **Preview:** Watch your widget update in real time
4. **Generate a URL:** Click "Generate Widget URL" to get your embed link
5. **Embed in Notion:**
   - Copy the generated URL
   - Type `/embed` in Notion
   - Paste the URL
   - Done!

## Project Structure

```
├── app/
│   ├── api/
│   │   └── render/        # Widget render endpoint
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout
│   └── page.tsx           # Home page
├── components/
│   ├── ui/                # Reusable UI components
│   └── widget-preview.tsx # Live widget preview
├── lib/
│   ├── utils.ts           # Helper functions
│   └── timezones.ts       # Time zone data
└── public/                # Static files
```

## API Routes

### `/api/render`

Renders widgets based on URL parameters.

**Parameters:**
- `type`: Widget type (clock, weather, countdown)
- `tz`: Time zone (for the clock widget)
- `clockType`: Clock display type (12h, 24h, analog)
- `seconds`: Show seconds (true/false)
- `city`: City name (for the weather widget)
- `units`: Temperature units (celsius/fahrenheit)
- `forecast`: Forecast type (today/3day)
- `event`: Event name (for the countdown widget)
- `date`: Event date (YYYY-MM-DD)
- `bg`: Background color (hex or "transparent")
- `color`: Text color (hex)
- `font`: Font family (sans, serif, mono)
- `padding`: Padding size (small, medium, large)

## Deployment

This project is optimized for deployment on Vercel:

1. Push your code to GitHub
2. Import the project into Vercel
3. Deploy with zero configuration

## Future Improvements

- [ ] Live weather API integration
- [ ] Additional widget types (quotes, images, etc.)
- [ ] Custom font upload support
- [ ] Widget template gallery
- [ ] User accounts and saved widgets
- [ ] Animation options

## Contributing

Contributions are welcome! Feel free to send a Pull Request.

## License

This project is open source and available under the [MIT License](LICENSE).

## Acknowledgments

- Built with [Next.js](https://nextjs.org/)
- UI components from [Radix UI](https://www.radix-ui.com/)
- Icons from [Lucide](https://lucide.dev/)
- Styled with [Tailwind CSS](https://tailwindcss.com/)
