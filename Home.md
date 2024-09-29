
# **Remedy Audit AI API**

### **Overview**
- **Description**: This API analyzes task data using Google Gemini AI to determine if tasks meet the SMART criteria: Specific, Measurable, Achievable, Relevant, and Time-bound.
- **Version**: 1.0.0

### **Servers**
- **Production Server**: `https://auditai.apis.remedyway.om`
- **Mock Server**: `https://virtserver.swaggerhub.com/OrjuwanAl-Wadeai/auditAI/1.0.0`

### **Endpoints**

#### **POST /**
This endpoint analyzes an array of tasks to assess their SMART criteria.

**Request Parameters**
- **x-api-key** (header): Your API key for authorization. *(required)*

**Request Body**
- Format: JSON object containing tasks to be analyzed.

**Example Request Body**:
```json
{
    "tasks": [
        {
            "Task": "Reduce customer service response time"
        }
    ]
}
```

**Responses**
- **200 OK**: Successful analysis results.
  - **Response Body**:
    ```json
    [
        {
            "Task": "Reduce customer service response time",
            "isSmart": false,
            "Reason": "Lacks measurable goal.",
            "Recommendations": "Define a specific target.",
            "Examples": ["Reduce response time to 2 hours by Q4."]
        }
    ]
    ```

- **400 Bad Request**: Missing or invalid body data.
  - **Response Body**:
    ```json
    {
        "error": "Bad Request",
        "message": "Content-Type must be application/json"
    }
    ```

- **405 Method Not Allowed**: A non-POST request was made.
  - **Response Body**:
    ```json
    {
        "error": "Method Not Allowed",
        "message": "Only POST requests are allowed"
    }
    ```

- **500 Internal Server Error**: Indicates a server-side issue during analysis.
  - **Response Body**:
    ```json
    {
        "error": "Internal Server Error"
    }
    ```

### **Schemas**

**Request Body Schema**
- **tasks**: *(required)* Array of task objects.

**Response Schemas**
- **Response Body (200 OK)**
  - **Task**: The analyzed task.
  - **isSmart**: Boolean indicating if the task meets SMART criteria.
  - **Reason**: Justification for the SMART evaluation.
  - **Recommendations**: Suggestions for improvement.
  - **Examples**: Improved task examples.

- **Response Body (400 Bad Request)**
  - **error**: Error message.
  - **message**: Additional details about the error.

- **Response Body (405 Method Not Allowed)**
  - **error**: Error message.
  - **message**: Explanation of the error.

- **Response Body (500 Internal Server Error)**
  - **error**: Error message.

### **Security**
- **API Key Authentication**: 
  - **Name**: `x-api-key`
  - **Location**: Header