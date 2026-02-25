# Weather Data Application

This Spring Boot application provides a comprehensive weather data management system with sample data automatically generated for testing and development.

## Features

- **Automatic Sample Data Generation**: Generates realistic weather data for the entire year when the database is empty
- **REST API**: Complete CRUD operations for weather data
- **Data Analysis**: Temperature statistics and monthly reports
- **CSV Import/Export**: Upload and download weather data in CSV format

## Database Configuration

The application uses MySQL database with the following configuration:
- **Database**: `weatherdb`
- **Username**: `root`
- **Password**: `Kruthickm5364`
- **URL**: `jdbc:mysql://localhost:3306/weatherdb`

## Sample Data Details

### Generated Data Range
- **Period**: January 1, 2023 to December 31, 2023 (365 days)
- **Total Records**: 365 weather entries
- **Auto-Generation**: Only when database is empty

### Weather Parameters
- **Date**: Daily entries for the entire year
- **Weather Condition**: Seasonal patterns (Sunny, Cloudy, Rainy, etc.)
- **Temperature**: Realistic seasonal variations (5°C in winter to 32°C in summer)
- **Humidity**: 40-80% with random variations
- **Pressure**: 990-1030 hPa
- **Heat Index**: Calculated for hot and humid conditions

### Seasonal Patterns
- **Summer (Jun-Aug)**: Mostly Sunny, Partly Cloudy, Clear
- **Winter (Dec-Feb)**: Cloudy, Overcast, Rainy, Snowy, Foggy
- **Spring/Fall**: Mixed weather conditions

## API Endpoints

### Data Management
- `GET /api/weather/` - API documentation
- `GET /api/weather/all` - Get all weather data
- `GET /api/weather/data-status` - Check database status and record count
- `POST /api/weather/upload` - Upload CSV file with weather data

### Data Retrieval
- `GET /api/weather?month=1&day=1` - Get weather for specific month and day
- `GET /api/weather/month/1` - Get all weather for a specific month
- `GET /api/weather/stats/2023` - Get temperature statistics for a year

### Sample Data
- `GET /api/weather/sample-data` - Generate and download sample CSV data

## Running the Application

1. **Start MySQL Server**
   ```bash
   # Make sure MySQL is running on localhost:3306
   # Create database if it doesn't exist
   mysql -u root -p
   CREATE DATABASE IF NOT EXISTS weatherdb;
   ```

2. **Run the Spring Boot Application**
   ```bash
   mvn spring-boot:run
   ```

3. **Access the Application**
   - Application runs on `http://localhost:8080`
   - API endpoints available at `http://localhost:8080/api/weather/`

## Sample Data Usage Examples

### Check Database Status
```bash
curl http://localhost:8080/api/weather/data-status
```

### Get Weather for January 1st
```bash
curl "http://localhost:8080/api/weather?month=1&day=1"
```

### Get Monthly Statistics for 2023
```bash
curl http://localhost:8080/api/weather/stats/2023
```

### Get All Weather Data for July
```bash
curl http://localhost:8080/api/weather/month/7
```

## CSV Format

The application accepts CSV files with the following format:
```csv
date,weather_condition,temperature,humidity,pressure,heat_index
2023-01-01,Sunny,15.2,65.5,1012.3,16.1
2023-01-02,Cloudy,12.8,72.3,1008.7,
```

### Field Descriptions
- **date**: Date in YYYY-MM-DD format
- **weather_condition**: Weather condition description
- **temperature**: Temperature in Celsius
- **humidity**: Humidity percentage (0-100)
- **pressure**: Atmospheric pressure in hPa
- **heat_index**: Heat index in Celsius (optional)

## Data Analysis Features

The application provides various data analysis capabilities:
- **Monthly Temperature Statistics**: Max, min, and median temperatures
- **Seasonal Weather Patterns**: Automatic categorization by season
- **Historical Data**: Query weather data by date ranges
- **Statistical Reports**: Temperature trends and variations

## Development Notes

- The sample data is generated using realistic weather patterns
- Temperature variations follow seasonal trends
- Weather conditions are selected based on seasonal probabilities
- Heat index is automatically calculated for appropriate conditions
- All generated data follows the same schema as real weather data

## Troubleshooting

### Database Connection Issues
1. Ensure MySQL server is running
2. Verify database `weatherdb` exists
3. Check username/password credentials
4. Confirm MySQL port (default: 3306)

### Sample Data Not Generated
1. Check if database already contains data
2. Look at application logs for initialization messages
3. Verify `DataInitializer` component is properly configured

### API Issues
1. Check application is running on port 8080
2. Verify endpoint URLs are correct
3. Check browser console for JavaScript errors (if using web interface)
