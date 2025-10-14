# Deployment Guide

This guide provides a high-level overview of deploying the Legacy Builder application to a cloud provider like AWS or Google Cloud Platform (GCP).

## Backend Deployment (Node.js API)

1.  **Containerization:** Use Docker to containerize the Node.js application. Create a `Dockerfile` in the `backend/api` directory.
2.  **Database:** Set up a managed MongoDB instance (e.g., MongoDB Atlas, AWS DocumentDB, or a self-hosted instance on a VM).
3.  **Deployment Service:**
    *   **AWS:** Deploy the container to Amazon Elastic Container Service (ECS) or AWS App Runner.
    *   **GCP:** Deploy the container to Google Cloud Run or Google Kubernetes Engine (GKE).
4.  **Environment Variables:** Configure environment variables for the database connection string, JWT secret, and other sensitive information.
5.  **CI/CD:** Implement a CI/CD pipeline using services like AWS CodePipeline, Google Cloud Build, or GitHub Actions to automate the build and deployment process.

## Matching Service Deployment (Python)

1.  **Containerization:** Containerize the Python service using Docker.
2.  **Deployment Service:**
    *   **AWS:** Deploy as a serverless function using AWS Lambda or as a container on ECS.
    *   **GCP:** Deploy as a serverless function using Google Cloud Functions or as a container on Cloud Run.
3.  **Communication:** The matching service can communicate with the main API via a message queue (e.g., AWS SQS, Google Cloud Pub/Sub) or direct API calls.

## Frontend Deployment (React Native)

The React Native application is a mobile app and is not deployed to the cloud in the same way as the backend.

1.  **Build:** Create production builds for iOS and Android using the respective build tools (Xcode and Android Studio).
2.  **App Store Submission:**
    *   **iOS:** Submit the `.ipa` file to the Apple App Store.
    *   **Android:** Submit the `.aab` or `.apk` file to the Google Play Store.
3.  **Configuration:** The mobile app will need to be configured with the URL of the deployed backend API. This can be managed through environment variables or a configuration file.
