Welcome to the GoogleCloudAPIDemo wiki!

Link to the deployed application: https://googlecloudapidemo-802580490310.us-central1.run.app/analyze

## Demonstration Screenshots
### Home Page
<img width="1710" alt="image" src="https://github.com/user-attachments/assets/e7343c4d-e797-4e32-8fea-88916dfd6d4c" />

### Results Page
<img width="1710" alt="image" src="https://github.com/user-attachments/assets/c6edc498-15d5-444a-b4eb-49fafbae272f" />

# Explanation of the code
**Authentication with Google Cloud:**

```javascript
// Check if direct credentials are provided in environment variables
if (process.env.GCP_PROJECT_ID && process.env.GCP_CLIENT_EMAIL && process.env.GCP_PRIVATE_KEY) {
  // Use credentials directly from environment variables
  visionClientOptions.credentials = {
    client_email: process.env.GCP_CLIENT_EMAIL,
    private_key: process.env.GCP_PRIVATE_KEY.replace(/\\n/g, '\n'),
    project_id: process.env.GCP_PROJECT_ID
  };
  console.log('Using credentials directly from environment variables');
}
```

This code initializes the Google Cloud Vision client using credentials directly from environment variables, which is more secure than using a key file.

**Fallback Mock Client:**

```javascript
// For demo purposes, create a mock client for local testing
let visionClient;
let usingMockClient = false;

try {
  visionClient = new vision.ImageAnnotatorClient(visionClientOptions);
  console.log('Vision API client initialized with options:',
    Object.keys(visionClientOptions).length ? visionClientOptions : 'default credentials');
} catch (error) {
  console.warn('Failed to initialize real Vision API client:', error.message);
  console.warn('Using mock Vision API client for demo purposes');
  
  // Create a mock client that returns sample data
  usingMockClient = true;
  visionClient = {
    labelDetection: async () => {
      return [{
        labelAnnotations: [
          { description: 'Sample label 1', score: 0.95 },
          { description: 'Sample label 2', score: 0.85 },
          // ...more sample labels
        ]
      }];
    }
  };
}
```

This provides a graceful fallback when credentials aren't available, allowing for local development and testing without real API access.

**Image Analysis Route:**

```javascript
app.post('/analyze', upload.single('image'), async (req, res) => {
  try {
    // Check if file was uploaded
    if (!req.file) {
      return res.status(400).send('No image file uploaded.');
    }

    const imagePath = req.file.path;
    
    // Add a note if we're using the mock client
    if (usingMockClient) {
      console.log('Using mock Vision API client for this request');
    }
    
    // Perform label detection on the uploaded image
    const [result] = await visionClient.labelDetection(imagePath);
    const labels = result.labelAnnotations;
    
    // Render the results page
    res.render('result', {
      imageUrl: `/${imagePath}`,
      labels: labels,
      usingMockClient: usingMockClient
    });
    
  } catch (error) {
    // Error handling with fallback to mock data
    // ...
  }
});
```

This route handles image uploads, processes them with the Vision API, and renders the results.

#### 3. Frontend Components

**Upload Form (public/index.html):**
- Provides a user-friendly interface for image uploads
- Includes client-side image preview functionality
- Uses responsive design for mobile and desktop

**Results Page (views/result.ejs):**
- Displays the uploaded image alongside detected labels
- Shows confidence scores for each label
- Includes notices when using mock data
- Provides a button to analyze another image

## Deployment to Google App Engine

### Configuration (app.yaml)

The `app.yaml` file configures the application for Google App Engine:

```yaml
runtime: nodejs16

env_variables:
  # Environment variables are set here for production
  # Note: Sensitive values should be set using the Cloud Console

handlers:
  # Serve static files
  - url: /(.+\.(gif|png|jpg|css|js|ico))$
    static_files: public/\1
    upload: public/.*\.(gif|png|jpg|css|js|ico)$

  # Serve the uploads directory
  - url: /uploads/(.+)
    static_files: uploads/\1
    upload: uploads/.*

  # All other requests are handled by the Node.js app
  - url: /.*
    script: auto
```

## Deploying to Google Cloud Run
The Application was first pushed into a Github repository and then it was deployed to the Google Cloud Run using the `Continuously Deploy from Github Repository` option in Google Cloud Run

State of the System - The Application works as intended with full required functionality and User-Friendly UI