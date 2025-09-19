# Incantation Bowl - 3D Interactive Experience

An interactive 3D exploration of an Aramaic Incantation Bowl (Object B2923) from the Penn Museum collection.

## About the Project

This project presents a digitized incantation bowl in an interactive 3D format, allowing users to explore the artifact and learn about its historical significance. The bowl dates back to ancient Mesopotamia and contains protective spells written in Aramaic.

## Features

- 3D model viewer with interactive hotspots
- Detailed translations of the Aramaic inscriptions
- Historical context and archaeological information
- Mobile AR support
- Responsive design

## Local Development

1. Clone the repository:
```bash
git clone https://github.com/olivia-em/incantationbowl.git
cd incantationbowl
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The site will be available at `http://localhost:3000`

## Deployment to GitHub Pages

### Automatic Deployment
This repository is configured with GitHub Actions for automatic deployment. Simply push to the `main` branch and the site will be automatically deployed to GitHub Pages.

### Manual Deployment
You can also deploy manually using:
```bash
npm run deploy
```

## Project Structure

- `index.html` - Main page with 3D model viewer
- `workflow.html` - Documentation of the digitization process
- `style.css` - Styling for the site
- `script.js` - JavaScript functionality
- `assets/` - Images and other media files

## Technologies Used

- [Model Viewer](https://modelviewer.dev/) - For 3D model display
- HTML5/CSS3/JavaScript
- GitHub Pages for hosting
- Reality Capture for 3D reconstruction
- Blender for 3D model processing

## Credits

**Digital Humanities Project by Olivia Lee**

### Citations:
- Levy, B. B. 1990. Planets, Potions and Parchments: Scientifica Hebraica from the Dead Sea Scrolls to the Eighteenth Century. Montreal. Jewish Public Library.
- Montgomery, James A. 1913. Aramaic Incantation Texts from Nippur. The University Museum.
- Berger, Michele W. "The Story the Bowls Tell." Penn Today, September 6, 2022.

## License

See LICENSE file for details.
