# Passenger Travel Calculator 

An interactive Python tool that takes a destination city, calculates passenger ticket fares using OpenStreetMap location data, and converts the total cost using the Frankfurter Currency API.

##  How to Setup and Run
1. Install the required requests library:
   ```bash
   pip install requests
   ```
2. Run the tool in your terminal:
   ```bash
   python passenger_tool.py
   ```

##  Project composition
* **User Input:** Dynamically takes city, passenger headcount, class, and currency.
* **Two APIs Connected:** Combines OpenStreetMap (Geocoding) and Frankfurter (Currency Exchange).
* **File Output:** Saves the combined results neatly into a local `.json` file.
* **Error Handling:** Gracefully handles missing locations or network connection drops.
