# Horoscope Generator
A comprehensive Python and MySQL application that generates daily horoscopes for all zodiac signs, with features for categorisation (love, career, health, etc.), personalised user favourites, and detailed zodiac sign insights.

## Table of Contents
- [Project Overview](#project-overview)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [Folder Structure](#folder-structure)
- [Screenshots](#screenshots)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)
- [References](#references)

## Project Overview
This project automates the generation, storage, and presentation of daily horoscopes for all zodiac signs using a menu-driven Python CLI backed by a MySQL database. The application encompasses multiple prediction domains—love, career, health, finance, and overall outlook—and provides users with the ability to interact with zodiac signs, save favourites, and view detailed information, aligning with best practices for modular and maintainable academic projects.[10]

## Features
- Generate daily horoscopes for each zodiac sign with category diversification
- Secure database connection and initialisation
- Store and retrieve zodiac sign details
- Save and view favourite signs for each user
- Discover your zodiac sign by birthdate
- Extensible prediction templates for all categories
- Console interface with robust input validation
- Unique daily prediction per sign (no duplicates)
- Clean and modular code structure for maintainability

# Technologies Used
- Python 3.x
  - Core libraries: random, datetime, typing, getpass
- MySQL database
  - Tables: `zodiac_signs`, `horoscope_categories`, `prediction_templates`, `daily_horoscopes`, `user_favorites`
- mysql-connector-python

## Installation
1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/horoscope-generator.git
   cd horoscope-generator
   ```

2. **Install dependencies**
   ```bash
   pip install mysql-connector-python
   ```

3. **Prepare MySQL**
   - Create a database named `horoscope_generator` (the app can initialise tables)
   - Grant user access privileges

## Usage
1. **Run the application**
   ```bash
   python main.py
   ```
2. **On first run, choose to initialise the database if prompted.**
3. **Use the main menu to:**
   - Get today’s horoscope
   - Find zodiac sign by birthdate
   - Generate all horoscopes for the day
   - View details about zodiac signs
   - Add a sign to your favourites
   - View your favourites

*User credentials for the database are entered securely at runtime.*

## Folder Structure
- `main.py` – Entry point and main menu logic
- `HoroscopeGenerator` – Central class with all major functionality
- Database tables and initial data are generated automatically on request
- PDF documentation included in repo for academic reference

## Screenshots
_Display screenshots illustrating:_
- Main menu navigation
- Example daily horoscope output
- Adding and viewing favourite signs

## Testing
- Manual testing via all menu options
- Validation of generated data in database tables
- Error handling and input validation are tested at each workflow step

## Contributing
Pull requests are welcome! For major changes, please open an issue to discuss proposed updates first.

## License
This project is licensed for educational use. See LICENSE for details.

## References
- [BuildYourOwnProject VITyarthi Guidelines](#) – for report and requirement structure[10]
- Python & MySQL documentation

[3](https://github.com/topics/readme-template)
[4](https://github.com/KalyanM45/Data-Science-Project-Readme-Template)
[5](https://realpython.com/readme-python-project/)
[6](https://www.makeareadme.com)
[7](https://github.com/catiaspsilva/README-template)
[8](https://github.com/topics/template-readme)
[9](https://github.com/topics/project-readme)
[10](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/145896955/7b265547-bde5-42e1-8514-0eaccc760a7e/BuildYourOwnProject.pdf)
