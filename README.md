# Modern Unit Converter

A sleek, feature-rich unit conversion web application built as a single HTML file with embedded CSS and JavaScript. No build process or external dependencies required.

![Unit Converter Screenshot](https://via.placeholder.com/800x400/6366f1/ffffff?text=Modern+Unit+Converter)

## Features

### Core Features
- **9 Conversion Categories**: Length, Weight/Mass, Temperature, Volume, Area, Speed, Time, Data Storage, and Pressure
- **Live Conversion**: Real-time calculation as you type - no convert button needed
- **Swap Units**: Quick unit swapping with animated button
- **Scientific Notation**: Automatic handling of very large/small numbers
- **Conversion Formula**: Display of the conversion factor or formula used

### Advanced Features
- **Searchable Dropdowns**: Filter units within dropdown menus for quick selection
- **Conversion History**: Track and restore the last 5 conversions
- **Copy to Clipboard**: One-click result copying with visual feedback
- **Keyboard Shortcuts**: Press Enter to navigate between fields or swap units
- **Dark/Light Mode**: Toggle between themes (in-memory state, resets on refresh)
- **Smooth Animations**: Polished transitions for all interactions

### Design Features
- **Modern UI**: Card-based layout with glassmorphism effects
- **Responsive Design**: Fully functional on mobile, tablet, and desktop
- **Gradient Accents**: Indigo/violet color palette with soft shadows
- **Icon Integration**: Lucide icons for visual clarity
- **Custom Scrollbars**: Styled scrollbars for dropdown menus

## How to Run

### Option 1: Direct File Opening
Simply open the `index.html` file in any modern web browser:
```bash
# On macOS
open index.html

# On Windows
start index.html

# On Linux
xdg-open index.html
```

### Option 2: Local Server (Recommended)
For the best experience, serve the file through a local server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (http-server)
npx http-server -p 8000

# Using PHP
php -S localhost:8000
```

Then navigate to `http://localhost:8000` in your browser.

### Option 3: Deploy Online
Upload the `index.html` file to any static hosting service:
- GitHub Pages
- Netlify
- Vercel
- Firebase Hosting
- AWS S3

## File Structure

```
project/
└── index.html          # Single file containing HTML, CSS, and JavaScript
└── README.md           # Documentation file
```

The entire application is contained within a single HTML file for maximum portability and simplicity.

## Supported Unit Categories

### Length
- Meter (m), Kilometer (km), Centimeter (cm), Millimeter (mm)
- Micrometer (μm), Nanometer (nm)
- Mile (mi), Yard (yd), Foot (ft), Inch (in)
- Nautical Mile (nmi)

### Weight/Mass
- Kilogram (kg), Gram (g), Milligram (mg)
- Metric Ton (t)
- Pound (lb), Ounce (oz), Stone (st)
- US Ton, UK Ton

### Temperature
- Celsius (°C), Fahrenheit (°F)
- Kelvin (K), Rankine (°R)
- *Note: Temperature uses special conversion formulas, not simple multiplication*

### Volume
- Liter (L), Milliliter (mL)
- Cubic Meter (m³), Cubic Centimeter (cm³)
- Gallon (US/UK), Quart (US), Pint (US/UK)
- Cup (US), Fluid Ounce (US)
- Tablespoon (US), Teaspoon (US)

### Area
- Square Meter (m²), Square Kilometer (km²)
- Square Centimeter (cm²), Square Millimeter (mm²)
- Hectare (ha), Acre (ac)
- Square Mile (mi²), Square Yard (yd²)
- Square Foot (ft²), Square Inch (in²)

### Speed
- Meter/Second (m/s)
- Kilometer/Hour (km/h), Mile/Hour (mph)
- Knot, Foot/Second (ft/s)
- Mach

### Time
- Second (s), Millisecond (ms)
- Microsecond (μs), Nanosecond (ns)
- Minute (min), Hour (h)
- Day, Week, Month, Year

### Data Storage
- Byte (B), Kilobyte (KB), Megabyte (MB)
- Gigabyte (GB), Terabyte (TB), Petabyte (PB)
- Bit, Kilobit, Megabit, Gigabit

### Pressure
- Pascal (Pa), Kilopascal (kPa)
- Bar, Millibar (mbar)
- PSI (Pounds per Square Inch)
- Atmosphere (atm)
- Torr, mmHg

## Technical Details

### Built With
- **HTML5**: Semantic structure
- **Tailwind CSS v4**: Utility-first styling via CDN
- **Lucide Icons**: Modern icon library
- **Vanilla JavaScript**: No frameworks, pure ES6+

### Browser Compatibility
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Performance Features
- Single file architecture - minimal HTTP requests
- No external dependencies except CDN resources
- Efficient DOM updates
- Debounced input handling
- Lightweight animations using CSS transforms

## Known Limitations

1. **No localStorage**: Theme preference and history are not persisted between sessions (by design requirement)
2. **No Service Worker**: Offline functionality not implemented
3. **No PWA Features**: Cannot be installed as a standalone app
4. **Limited History**: Only stores last 5 conversions
5. **Temperature Precision**: Very large temperature conversions may have minor floating-point precision issues
6. **No Unit Abbreviations**: Full unit names displayed instead of symbols in dropdowns
7. **No Batch Conversion**: One conversion at a time only

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Enter` | Navigate between fields or swap units |
| `Escape` | Close dropdown menus |
| `Tab` | Navigate through interactive elements |

## Code Organization

The JavaScript code is organized into logical sections:

```javascript
// 1. DATA & CONFIGURATION
// - Category definitions
// - Unit factors and names
// - State management

// 2. CONVERSION LOGIC
// - convertValue(): Main conversion function
// - convertTemperature(): Special temperature handling
// - getFormula(): Formula text generation
// - formatNumber(): Number formatting with scientific notation

// 3. UI RENDERING
// - init(): App initialization
// - renderCategories(): Category button grid
// - loadCategory(): Category switching
// - renderUnitList(): Dropdown population
// - performConversion(): Main conversion UI update
// - renderHistory(): History list rendering

// 4. EVENT HANDLERS
// - Click events for all interactive elements
// - Input event for live conversion
// - Keyboard shortcuts
// - Theme toggle
```

## Customization

### Adding New Units
To add a new unit to an existing category, edit the `categories` object:

```javascript
length: {
    name: 'Length',
    icon: 'ruler',
    units: {
        // Add your new unit here
        newunit: { 
            name: 'New Unit Name', 
            factor: 1.0  // Conversion factor to base unit (meter)
        }
    }
}
```

### Adding New Categories
To add a completely new category:

```javascript
newcategory: {
    name: 'Category Name',
    icon: 'icon-name',  // Lucide icon name
    units: {
        base: { name: 'Base Unit', factor: 1 },
        other: { name: 'Other Unit', factor: 0.1 }
    }
}
```

### Changing Colors
Modify the CSS custom properties in the `<style>` section:

```css
@theme {
    --color-primary: #6366f1;      /* Change primary color */
    --color-primary-hover: #4f46e5; /* Change hover color */
    --color-secondary: #8b5cf6;     /* Change secondary color */
}
```

## License

This project is open source and available under the MIT License.

## Credits

- Icons: [Lucide](https://lucide.dev/)
- Styling: [Tailwind CSS](https://tailwindcss.com/)
- Font: [Inter](https://fonts.google.com/specimen/Inter) by Google Fonts

---

**Note**: This is a demonstration project showcasing modern web development practices. For production use, consider adding localStorage persistence, service workers for offline support, and comprehensive error handling.