# Uber Trip Analysis | Power BI Dashboard

## Project Overview

This project analyzes Uber trip data using Microsoft Power BI to uncover insights into booking trends, revenue generation, trip efficiency, vehicle preferences, and ride demand.

The dashboard provides an interactive analytical solution to support business decision-making, operational efficiency, and resource allocation.

## Business Objectives

- Analyze overall booking and revenue performance.
- Identify peak and off-peak ride demand.
- Understand customer payment and vehicle preferences.
- Identify frequently used pickup and drop-off locations.
- Analyze trip distance and duration.
- Enable detailed trip-level data exploration.

## Tools and Technologies

- Microsoft Power BI Desktop
- Microsoft Excel
- Power Query
- DAX (Data Analysis Expressions)
- Data Modeling
- Data Visualization
- Business Intelligence

## Dataset Description

The project uses two Excel datasets covering Uber trips in June 2024.

### Trip Details Table

Contains 103,728 trip records with the following attributes:

- Trip ID
- Pickup Time
- Drop Off Time
- Passenger Count
- Trip Distance
- Pickup Location ID
- Drop Off Location ID
- Fare Amount
- Surge Fee
- Vehicle Type
- Payment Type

### Location Table

Contains 265 location records with the following attributes:

- LocationID
- Location
- City

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Bookings | 103,728 |
| Total Booking Value | $1,553,672.80 |
| Average Booking Value | $15 |
| Total Trip Distance | 348,933.81 miles |
| Average Trip Distance | 3 miles |
| Average Trip Time | 16 minutes |

## Dashboard 1: Overview Analysis

This dashboard provides a comprehensive overview of Uber trip performance.

Features:

- Six key performance indicators
- Dynamic measure selector
- Payment type analysis
- Day and night trip analysis
- Vehicle type performance
- Daily booking and revenue trends
- Pickup and drop-off location analysis
- Top five pickup locations
- Date and city filters

## Dashboard 2: Time Analysis

This dashboard focuses on ride demand across different time intervals.

Features:

- Bookings by pickup time
- Bookings by day of the week
- Hourly and daily demand heatmap
- Dynamic metric selection
- Peak and off-peak demand analysis

## Dashboard 3: Trip Details

This dashboard provides granular information about individual trips, including pickup date, pickup time, vehicle type, payment method, passenger count, trip distance, booking value, and location.

## Key Business Insights

- UberX was the most popular vehicle type, generating 38,744 bookings and approximately $583,880 in booking value.
- Sunday recorded the highest booking volume at approximately 19.2K bookings.
- Friday recorded the lowest booking volume.
- Ride demand was generally higher during afternoon hours.
- Penn Station/Madison Sq West was the most frequent pickup location.
- Upper East Side North was the most frequent drop-off location.
- The longest recorded trip was 144.1 miles.

## Business Recommendations

- Increase driver availability during peak demand hours.
- Optimize vehicle allocation based on customer preferences.
- Improve driver distribution around high-demand pickup locations.
- Evaluate pricing strategies during peak and off-peak periods.
- Monitor booking and revenue trends to support operational planning.

## Skills Demonstrated

- Data Cleaning and Transformation
- Data Modeling and Relationships
- DAX Measures and Calculated Columns
- Dynamic Measure Selection
- Conditional Formatting
- Interactive Slicers
- Dashboard Navigation
- Bookmarks
- Business KPI Analysis
- Data Storytelling

## Conclusion

This project demonstrates how Power BI can transform raw transportation data into actionable business insights through interactive dashboards, dynamic metrics, and detailed data analysis.

## Acknowledgments

Project reference and business requirements: Swapnjeet S.

Dashboard implementation completed as a personal data analytics portfolio project.
