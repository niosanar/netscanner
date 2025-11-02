# NetScanner

A comprehensive tool for detecting and analyzing network anomalies, security vulnerabilities, and potential threats in web applications and network traffic.

## Overview

Network Anomaly Detector is a powerful application that combines network traffic analysis, security scanning, and anomaly detection to help identify potential security issues, performance bottlenecks, and suspicious activities in your network and web applications.

## Features

- **Network Traffic Analysis**: Monitor and analyze network requests and responses
- **Anomaly Detection**: Identify unusual patterns and potential security threats using machine learning algorithms
- **Security Scanning**: Check for common security vulnerabilities and missing security headers
- **Performance Monitoring**: Detect slow requests and performance bottlenecks
- **Interactive Dashboard**: Visualize network activity and anomalies in real-time
- **URL Analysis**: Analyze websites for potential security issues
- **PDF Report Generation**: Create detailed security reports in PDF format

## Installation

### Prerequisites

- Python 3.8+
- Node.js and npm (for Puppeteer)

### Setup

1. Clone the repository:
   ```
   git clone https://github.com/yourusername/network-anomaly-detector.git
   cd network-anomaly-detector
   ```

2. Install Python dependencies:
   ```
   pip install -r requirements.txt
   ```

3. Install Node.js dependencies:
   ```
   npm install
   ```

## Usage

1. Start the application:
   ```
   python backend/app.py
   ```

2. Open your browser and navigate to:
   ```
   http://localhost:5000
   ```

3. Use the interface to:
   - Analyze URLs for security vulnerabilities
   - Monitor network traffic
   - Generate security reports
   - View detected anomalies

## Project Structure

- `backend/`: Server-side code
  - `app.py`: Main Flask application
  - `detector.py`: Anomaly detection algorithms
  - `network_scanner.py`: Network scanning functionality
  - `security_analyzer.py`: Security analysis tools
  - `puppeteer_script.js`: Browser automation for network monitoring
- `frontend/`: Client-side code
  - `static/`: JavaScript and CSS files
  - `templates/`: HTML templates
- `data/`: Storage for logs and generated data

## Technologies Used

- **Backend**: Flask, Python, scikit-learn
- **Frontend**: HTML, CSS, JavaScript
- **Network Analysis**: Puppeteer, aiohttp
- **Data Processing**: pandas, numpy
- **Visualization**: Chart.js (via dashboard.js)

## License

This project is licensed under the terms of the license included in the repository.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.