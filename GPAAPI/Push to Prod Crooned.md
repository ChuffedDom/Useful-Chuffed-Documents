docker build --platform linux/amd64 -t crooned .
docker tag crooned gcr.io/crooned/crooned  
docker push gcr.io/crooned/crooned  
gcloud run deploy crooned-service --image gcr.io/crooned/crooned --platform managed --region europe-west2 --allow-unauthenticated