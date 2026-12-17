# Passenger multi-cities Travel Calculator 

A real-time interactive Python tool that calculates realistic distances, estimates travel time to take, and passagers fare betweeen two cities or gps-coordinate converted to your preferred grobal currency.

**No API keys required.**

##  How to Setup and Run

1. Prerequisites

• Python 3.8+ installed on your computer
• An active internet connection (no API keys or .env file needed)


2. Installation

   git clone [https://github.com/mainaeliud33-jyant/passenger-travel-calculator].git
   cd passenger-travel-calculator
pip install requests

3. Run the tool in your terminal:
   ``python "day3 exercise.py"
   ```
4. Example Usage
=========================================
  PASSENGER ROUTE & FARE CALCULATOR  
=========================================

Enter origin (city name OR 'lat, lon'): kisumu
Enter destination (city name OR 'lat, lon'): nairobi
Select transport mode (Bus / Car / Flight): bus
Enter number of passengers: 1
Enter travel class (Economy / First): economy
Target currency code (e.g., KES, EUR, GBP, USD): kes

Fetching live coordinates and routing data...

-----------------------------------------
 LIVE TRANSIT ESTIMATE (BUS)
-----------------------------------------
 From             : Kisumu, City of Kisumu, Kisumu, Kenya
 To               : Nairobi, Kenya
 Real Distance    : 353.10 km
 Est. Travel Time : 4h 29m (live road estimate)
 Passengers       : 1 (Economy)
 Fair Cost (USD)  : $14.12 USD
 Converted Cost   : 1,838.57 KES
-----------------------------------------
Saved live report to route_-0.1029109_-1.2890006_profile.json



##  Project composition
* **User Input:** Dynamically takes 2 city, passenger headcount, class, travel mode,and currency.
* **Three APIs Connected:** Combines OpenStreetMap (Geocoding), Project OSRM, and Frankfurter (Currency Exchange).
* **File Output:** Saves the combined results neatly into a local `.json` file.
* **Error Handling:** Gracefully handles missing locations or network connection drops.
