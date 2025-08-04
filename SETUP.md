# Setup Guide for PythonGraphQLRequestSample.py

This guide will help you set up and run the Python GraphQL request sample for the CESMII Smart Manufacturing Platform.

## Prerequisites

- Python 3.13.3 (or compatible version)
- Virtual environment support
- Internet connection for installing dependencies

## Setup Instructions

### 1. Create and Activate Virtual Environment

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment (Linux/Mac)
source venv/bin/activate

# On Windows, use:
# venv\Scripts\activate
```

### 2. Install Dependencies

```bash
# Install from requirements.txt
pip install -r requirements.txt

# Or install directly
pip install requests
```

### 3. Configure the Script

Before running the script, you need to configure it with your CESMII platform credentials:

1. **Update the GraphQL endpoint URL**: Edit `Samples/Python3/PythonGraphQLRequestSample.py` and replace:
   ```python
   instance_graphql_endpoint = "https://YOURINSTANCE.cesmii.net/graphql"
   ```
   with your actual CESMII instance URL.

2. **Set up Authenticator credentials**: You have two options:

   **Option A: Command line arguments (recommended)**
   ```bash
   python3 Samples/Python3/PythonGraphQLRequestSample.py \
     --authenticator "YourAuthenticatorName" \
     --password "YourAuthenticatorPassword" \
     --name "YourAuthenticatorBoundUserName" \
     --role "YourAuthenticatorRole" \
     --url "https://yourinstance.cesmii.net/graphql"
   ```

   **Option B: Manual Bearer Token**
   - Get your bearer token from the Developer menu > GraphQL - Request Header token in your CESMII instance
   - Update the `current_bearer_token` variable in the script

## Running the Script

### Basic Usage

```bash
# Activate virtual environment first
source venv/bin/activate

# Run with your credentials
python3 Samples/Python3/PythonGraphQLRequestSample.py \
  -a "YourAuthenticatorName" \
  -p "YourAuthenticatorPassword" \
  -n "YourUserName" \
  -r "YourRole" \
  -u "https://yourinstance.cesmii.net/graphql"
```

### Help

```bash
python3 Samples/Python3/PythonGraphQLRequestSample.py --help
```

## What the Script Does

1. **Authentication**: Attempts to authenticate with the CESMII platform using the provided credentials
2. **Token Management**: Automatically handles JWT token expiration and renewal
3. **GraphQL Query**: Executes a sample query to retrieve equipment data
4. **Error Handling**: Includes basic error handling for authentication failures

## Sample Output

When successful, the script will output:
- Challenge received message
- New token information
- JSON response from the GraphQL query containing equipment data

## Troubleshooting

1. **Import Errors**: Make sure the virtual environment is activated and dependencies are installed
2. **Authentication Failures**: Verify your authenticator credentials and instance URL
3. **Network Issues**: Ensure you have internet access and the CESMII instance is reachable

## Dependencies

- `requests` - For HTTP requests to the GraphQL endpoint
- `argparse` - For command-line argument parsing (built-in)
- `json` - For JSON data handling (built-in)

## Notes

- The script uses JWT authentication with automatic token renewal
- Bearer tokens are short-lived and the script handles expiration automatically
- Make sure your authenticator has the necessary permissions for the queries you want to execute