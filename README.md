🗺️ South Valley University Smart Map - Qena

An interactive WebGIS application designed to visualize the South Valley University campus in Qena. This project empowers students, faculty, and visitors to explore campus landmarks, search for specific buildings, and navigate the university grounds with precision using modern web mapping technologies.

✨ Key Features

📍 Interactive Interface

Full-screen, responsive map powered by the robust OpenLayers engine.

🔍 Smart Search

Instant search functionality to locate faculties, auditoriums, gates, and administrative buildings.

📏 Advanced Measurement

Precise tools to calculate distances between locations in meters and kilometers.

📌 Rich Data Popups

Interactive markers displaying detailed attributes (Name, Status, Category, and additional info) for each location.

🛰️ Multi-View Support

Seamless switching between OpenStreetMap (OSM) for street view and Satellite Imagery for a realistic aerial perspective.

📱 Mobile First Design

Fully optimized UI/UX for smartphones, tablets, and desktop screens.

🚀 Live Demo

You can explore the live map directly via the link below:

[Insert your GitHub Pages Link Here]

🛠️ Tech Stack

This project leverages modern web standards and powerful libraries:

Technology

Badge

Description

HTML5



Structural backbone of the application.

CSS3



Responsive styling and modern layout.

JavaScript



Core logic and map interaction (ES6).

OpenLayers



High-performance mapping library.

FontAwesome



Vector icons and UI elements.

📂 Project Structure

The project is architected as a Single File Application (SFA) to ensure ease of deployment and maintenance. The index.html file contains:

HTML Markup: The semantic structure.

CSS Styles: Embedded stylesheets for the UI.

JavaScript Engine: Map logic, event handling, and the embedded dataset.

⚙️ How to Update Data

The spatial data (coordinates, names, details) is embedded directly within the code as a CSV string variable for simplicity. To add or edit a location:

Open index.html in your text editor.

Search for the const csvDataString variable.

Add a new line following the existing format:

ID;Latitude;Longitude;Name;English_Name;Status;Section;Details;Abstract;University;Details_2


Save the file and refresh your browser.