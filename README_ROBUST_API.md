# Robust Weather Data API

A production-ready Spring Boot REST API for weather data management with comprehensive error handling, validation, and advanced features.

## 🚀 Enhanced Features

### **Robust Error Handling**
- **Consistent JSON Response Format**: All responses follow standardized structure
- **Detailed Error Codes**: Specific error codes for different failure scenarios
- **Input Validation**: Comprehensive parameter validation with meaningful error messages
- **Exception Handling**: Graceful handling of all edge cases

### **Advanced API Capabilities**
- **Pagination**: Efficient data retrieval with page/size parameters
- **Date Range Queries**: Flexible date-based data filtering
- **File Upload Validation**: Secure CSV upload with size and format validation
- **Comprehensive Statistics**: Detailed weather data analytics
- **Data Management**: Full CRUD operations with bulk operations

## 📊 API Endpoints

### **Data Retrieval**
```http
GET /api/weather/all?page=0&size=50&sortBy=date&sortDir=desc
```
- **Pagination**: `page` (default: 0), `size` (1-1000, default: 50)
- **Sorting**: `sortBy` (default: date), `sortDir` (asc/desc, default: desc)
- **Response**: Paginated weather data with metadata

```http
GET /api/weather?month=1&day=1
```
- **Validation**: month (1-12), day (1-31)
- **Response**: Weather data for specific month/day across all years

```http
GET /api/weather/month/1
```
- **Validation**: month (1-12)
- **Response**: All weather data for specific month

```http
GET /api/weather/date-range?startDate=2023-01-01&endDate=2023-12-31
```
- **Validation**: Valid dates in YYYY-MM-DD format
- **Response**: Weather data within date range

```http
GET /api/weather/stats/2023
```
- **Validation**: year (2000-2100)
- **Response**: Monthly temperature statistics for specified year

```http
GET /api/weather/summary
```
- **Response**: Comprehensive weather statistics including:
  - Total records count
  - Date range (min/max dates)
  - Temperature statistics (min, max, average)
  - Humidity statistics
  - Pressure statistics
  - Weather condition distribution

### **Data Management**
```http
POST /api/weather/upload
```
- **Validation**: 
  - File must be CSV format
  - Maximum file size: 10MB
  - File cannot be empty
- **Response**: Upload results with processed record count

```http
DELETE /api/weather/clear
```
- **Response**: Deletion confirmation with record count

### **Utility Endpoints**
```http
GET /api/weather/data-status
```
- **Response**: Database status and record count

```http
GET /api/weather/sample-data
```
- **Response**: Sample CSV data for testing

## 📋 Response Format

### **Success Response**
```json
{
  "success": true,
  "message": "Retrieved 50 records",
  "data": {
    "weather_data": [...]
  },
  "metadata": {
    "total_records": 465,
    "current_page": 0,
    "page_size": 50,
    "total_pages": 10,
    "has_next": true,
    "has_previous": false
  },
  "timestamp": "2023-12-25"
}
```

### **Error Response**
```json
{
  "success": false,
  "error_code": "NOT_FOUND",
  "message": "No weather data found for month 2 and day 30",
  "timestamp": "2023-12-25"
}
```

### **Error Codes**
- `NOT_FOUND`: Requested data not found
- `INVALID_FILE`: File upload validation failed
- `FILE_TOO_LARGE`: File exceeds size limit
- `INVALID_DATE_RANGE`: Invalid date range provided
- `INVALID_DATE`: Invalid date format
- `INTERNAL_ERROR`: Server processing error
- `UPLOAD_ERROR`: File processing error
- `DELETE_ERROR`: Data deletion error

## 🛡️ Input Validation

### **Parameter Constraints**
- **Month**: 1-12 (inclusive)
- **Day**: 1-31 (inclusive)
- **Year**: 2000-2100 (inclusive)
- **Page**: ≥ 0
- **Size**: 1-1000 (inclusive)
- **File Size**: ≤ 10MB
- **File Format**: CSV only

### **Date Format**
- **Format**: YYYY-MM-DD
- **Validation**: Automatic parsing with error handling
- **Range**: Start date must be before end date

## 📈 Statistics Features

### **Weather Summary**
- **Temperature**: Min, Max, Average, Count
- **Humidity**: Min, Max, Average
- **Pressure**: Min, Max, Average
- **Weather Conditions**: Frequency distribution
- **Date Range**: Coverage period

### **Monthly Statistics**
- **Maximum Temperature**: Highest recorded temperature
- **Minimum Temperature**: Lowest recorded temperature
- **Median Temperature**: Middle value temperature
- **Coverage**: All 12 months supported

## 🔒 Security Features

### **File Upload Security**
- **File Type Validation**: Only CSV files accepted
- **Size Limits**: 10MB maximum file size
- **Content Validation**: Proper CSV format required
- **Error Handling**: Graceful failure with detailed messages

### **Input Sanitization**
- **Parameter Validation**: All inputs validated
- **Range Checking**: Numeric parameters constrained
- **Format Validation**: Date and string formats verified
- **SQL Injection Prevention**: JPA/Hibernate protection

## 🚀 Performance Features

### **Pagination**
- **Efficient Loading**: Loads only requested data
- **Metadata**: Provides pagination information
- **Configurable**: Adjustable page sizes
- **Sorting**: Flexible sort options

### **Caching**
- **In-Memory Database**: H2 for fast access
- **Optimized Queries**: JPA query optimization
- **Batch Operations**: Bulk data processing

## 📊 Usage Examples

### **Get Paginated Weather Data**
```bash
curl "http://localhost:8081/api/weather/all?page=0&size=10"
```

### **Get Weather by Date Range**
```bash
curl "http://localhost:8081/api/weather/date-range?startDate=2023-06-01&endDate=2023-06-30"
```

### **Get Weather Summary**
```bash
curl "http://localhost:8081/api/weather/summary"
```

### **Upload CSV File**
```bash
curl -X POST -F "file=@weather.csv" http://localhost:8081/api/weather/upload
```

### **Error Handling Example**
```bash
curl "http://localhost:8081/api/weather?month=13&day=32"
# Returns: {"success": false, "error_code": "VALIDATION_ERROR", ...}
```

## 🛠️ Development Features

### **Comprehensive Logging**
- **SQL Logging**: Hibernate queries displayed
- **Error Tracking**: Detailed error messages
- **Performance Metrics**: Request timing information

### **Testing Support**
- **Sample Data Generation**: Automatic test data
- **H2 Console**: Database inspection tools
- **API Documentation**: Built-in endpoint documentation

### **Configuration**
- **Environment Profiles**: Dev/test/production support
- **Database Flexibility**: H2/MySQL support
- **Port Configuration**: Customizable port settings

## 📝 CSV Format

### **Required Format**
```csv
date,weather_condition,temperature,humidity,pressure,heat_index
2023-01-01,Sunny,15.2,65.5,1012.3,16.1
2023-01-02,Cloudy,12.8,72.3,1008.7,
```

### **Field Descriptions**
- **date**: Date in YYYY-MM-DD format (required)
- **weather_condition**: Weather description (required)
- **temperature**: Temperature in Celsius (required)
- **humidity**: Humidity percentage 0-100 (required)
- **pressure**: Atmospheric pressure in hPa (required)
- **heat_index**: Heat index in Celsius (optional)

## 🎯 Best Practices

### **API Usage**
- Use pagination for large datasets
- Validate inputs before sending requests
- Handle error responses appropriately
- Use appropriate HTTP methods

### **Data Management**
- Regular data backups recommended
- Monitor database size
- Use date range queries for efficiency
- Implement client-side caching

### **Error Handling**
- Always check response success status
- Handle specific error codes
- Implement retry logic for transient failures
- Log errors for debugging

This robust API provides enterprise-grade weather data management with comprehensive error handling, validation, and advanced features suitable for production environments.
