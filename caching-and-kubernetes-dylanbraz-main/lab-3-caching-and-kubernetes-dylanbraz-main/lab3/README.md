# Lab 3

The goal of lab3 is to extend the FastAPI application from lab2 with the following:

- API takes a list of inputs to predict instead of a single input.
- API will have a rudimentary Redis cache for the new /bulk-predict endpoint based on the inputs.
- Application deploys locally on a Kubernetes environment (Minikube).

## Prerequisites

1. **Docker**: Ensure Docker is installed and running on machine.
2. **Minikube**: Install Minikube to run a local Kubernetes cluster.
3. **kubectl**: Install kubectl to interact with Minikube.

## Setup and Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

2. Ensure all required dependencies are installed. This includes any Python libraries specified in code and requirements files.

## Building the Docker Image

To build the Docker image for the application, run the following command:

```bash
docker build -t <your-dockerhub-username>/python-api:latest .
```

If pushing to Docker Hub, push the image after building:

```bash
docker push <your-dockerhub-username>/python-api:latest
```

## Running the Application with Minikube

1. **Start Minikube**:

```bash
minikube start
```

2. **Load the Docker Image into Minikube** (if not pulling from Docker Hub):

```bash
minikube image load <your-dockerhub-username>/python-api:latest
```

3. **Deploy the Application**:

  Apply the Kubernetes deployment and service YAML files:

```bash
kubectl apply -f deployment-pythonapi.yaml
kubectl apply -f deployment-redis.yaml
```

4. **Check the Status**:

  Ensure the pods are running:

```bash
kubectl get pods -n <your-namespace>
```

5. **Access the Application**:

  Get the URL to access the service:

```bash
minikube service prediction-service -n <your-namespace> --url
```

## Testing the API
Test the API endpoints using curl or Postman.

### Example curl command for /predict and /bulk-predict endpoints:

**/predict endpoint**
```bash
curl -X POST "http://<minikube-url>/lab/predict" -H "Content-Type: application/json" -d '{
  "MedInc": 8.0,
  "HouseAge": 5.0,
  "AveRooms": 6.0,
  "AveBedrms": 1.0,
  "Population": 1000,
  "AveOccup": 3.0,
  "Latitude": 34.0,
  "Longitude": -118.0
}'
```

**/bulk-predict endpoint**
```bash
curl -X POST "http://<minikube-url>/lab/bulk-predict" -H "Content-Type: application/json" -d '{
  "houses": [
    {
      "MedInc": 8.0,
      "HouseAge": 5.0,
      "AveRooms": 6.0,
      "AveBedrms": 1.0,
      "Population": 1000,
      "AveOccup": 3.0,
      "Latitude": 34.0,
      "Longitude": -118.0
    },
    {
      "MedInc": 3.5,
      "HouseAge": 10.0,
      "AveRooms": 5.0,
      "AveBedrms": 1.2,
      "Population": 1500,
      "AveOccup": 2.5,
      "Latitude": 37.5,
      "Longitude": -122.0
    }
  ]
}'
```

Replace <minikube-url> with the URL obtained from the Minikube service command.

## Endpoints
- **GET** /hello - Greets the user. Requires a name parameter.
- **GET** /health - Checks the health of the service.
- **POST** /predict - Predicts based on the input JSON data for one house.
- **POST** /bulk-predict - Predicts for multiple houses in a single request.

## Troubleshooting
- **Redis Connection Issues**: Ensure the Redis pod is running and accessible. Use kubectl get pods -n <your-namespace> to check Redis status.

- **Image Not Found**: Make sure the Docker image is either loaded into Minikube or accessible on Docker Hub.

- **Internal Server Errors**: Check application logs for more information:

```bash
kubectl logs <pod-name> -c fastapi-container -n <your-namespace>
```
