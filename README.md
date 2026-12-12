# weather-provider
Weather Provider

A Python project designed to retrieve current weather information using external weather APIs.

The project demonstrates an object-oriented provider architecture that supports multiple weather data sources through a shared abstract interface.

Features

- Retrieve current weather data using geographic coordinates.
- Support for OpenWeatherMap API.
- Support for Open-Meteo API.
- Retrieve temperature and relative humidity.
- Normalize weather data into a consistent dictionary structure.
- Use abstract classes and inheritance for provider implementation.

Technologies Used

- Python
- Requests
- REST APIs
- Object-Oriented Programming (OOP)
- Abstract Base Classes (ABC)
- JSON

Installation

pip install requests

Usage

Create a weather provider and provide latitude and longitude coordinates.

For Open-Meteo, no API key is required.

For OpenWeatherMap, provide a valid API key.

Learning Objectives

This project demonstrates API integration, HTTP requests, JSON data handling, abstraction, inheritance, and provider-based software design.
