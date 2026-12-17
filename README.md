# Passenger multi-cities Travel Calculator

**[Launch Live Web App](https://streamlit.app)**

A real-time interactive Python tool that calculates realistic distances, estimates travel time to take, and passagers fare between two cities or gps-coordinate converted to your preferred grobal currency.

**No API keys required.**

##  How to Setup and Run

1. Prerequisites

• Python 3.8+ installed on your computer
• An active internet connection (no API keys or .env file needed)


2. Installation

   git clone [https://github.com/mainaeliud33-jyant/passenger-travel-calculator.git
cd passenger-travel-calculator]


   pip install requests streamlit


3. Run the tool in your terminal:
   ``streamlit run "day3 exercise.py"
   ```
4. Example Usage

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




##  Project composition
* **User Input:** Dynamically takes 2 city, passenger headcount, class, travel mode,and currency.
* **Three APIs Connected:** Combines OpenStreetMap (Geocoding), Project OSRM, and Frankfurter (Currency Exchange).
* **File Output:** get results neatly on streanlit dashboard that you can share or print.
* **Error Handling:** Gracefully handles missing locations or network connection drops.
