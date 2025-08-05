📌 Description
This project is a Date Formatter that allows users to select different date formats from a dropdown menu and dynamically displays the current date in the chosen format. It demonstrates:
-JavaScript Date handling
-DOM manipulation
-Template literals & string interpolation
-Event listeners for dynamic updates

🛠 Features
✅ Multiple Date Formats:
  yyyy-mm-dd (e.g., 2025-08-06)
  mm-dd-yyyy h Hours m Minutes (e.g., 08-06-2025 14 Hours 30 Minutes)
⚡ Real-time Update: Changes instantly when a new format is selected.
🎨 Simple & Clean UI: Built with HTML & CSS.

📂 File Structure
date-formatter/  
├── index.html          # Main HTML structure  
├── styles.css          # Styling for the UI  
└── script.js           # JavaScript logic for date formatting  
🔧 Setup & Usage
  Clone or Download the project.
  Open index.html in a web browser.
  Select a date format from the dropdown to see the result.
  
💡 How It Works
  script.js listens for changes in the <select> dropdown.
  When a new option is selected, the script:
  Gets the current date (month, day, year, hours, minutes).
  Uses a switch statement to format the date based on the selected option.
  Updates the displayed date using textContent.
  
🚀 Possible Extensions
  Add more formats (e.g., dd/mm/yyyy, 12-hour time).
  Include seconds or timezone support.
  Add a "Copy to Clipboard" button.

📜 License
  Open-source (MIT).
