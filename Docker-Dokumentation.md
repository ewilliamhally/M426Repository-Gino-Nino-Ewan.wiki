# Creating own docker images

Dockerfiles zum Projekt erstellen

Jedes dockerfile zuerst lokal testen

**Dockerfile frontend:**
![image](https://github.com/user-attachments/assets/2a1ef926-4faf-498a-bbec-50d02e68131e)
Dockerfile backend:
![image](https://github.com/user-attachments/assets/65b80fa4-afbf-4551-9c34-08b2e4742635)
lokal die files getestet frontend
![image](https://github.com/user-attachments/assets/0bab8674-e5b2-467c-9f54-cde05a175e7d)
Resultat des tests
![image](https://github.com/user-attachments/assets/f5245d0a-2adc-43e1-93b2-392f2ee349bb)
lokal backend container testing
![image](https://github.com/user-attachments/assets/0d5ec7be-3a70-47b6-b65d-6487902860f2)
docker-compose.yml file
![image](https://github.com/user-attachments/assets/2289de3e-51d7-4f7b-821b-9d6496ed4a57)
resultat lokal von docker compose up
![image](https://github.com/user-attachments/assets/535b5b80-045b-49e6-a91f-c3534ce66489)
![image](https://github.com/user-attachments/assets/55ebcf45-9be1-4e57-968e-ca7095d72c11)
mit postman Verbindung zum backend getestet. Von hier werden die Daten geholt:
![image](https://github.com/user-attachments/assets/c0ae950c-7a35-40be-a4a7-c318b9c0c496)
# Auf Azure Container Registry hochladen
Azure CLI installation
anhand von dieser offiziellen [Anleitung](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows?tabs=azure-cli)
![image](https://github.com/user-attachments/assets/a262749e-b5ae-416c-9e6e-a8f89503e400)
Resource Gruppe auf Azure erstellt:
![image](https://github.com/user-attachments/assets/b23432dd-410e-4205-b88c-b795de5cdc63)
Container Registry auf Azure erstellen
![image](https://github.com/user-attachments/assets/84117272-438f-4214-b312-0704ea2c9205)
Angaben bei der Erstellung
![image](https://github.com/user-attachments/assets/e3e44ff0-5f1f-4398-a65f-eb78ca31d770)
Access zur Registry (Username & Passwort)
![image](https://github.com/user-attachments/assets/7e32ca5f-cda0-4cd3-b2e6-99299779f5e6)
Über CLI von Azure mit den Daten der Registry einloggen
![image](https://github.com/user-attachments/assets/5eb15165-08f8-48d5-a66d-b170ab978c9b)
mit docker images alle container anzeigen um die Image ID zu sehen und anhand der image ID einen tag erstellen
![image](https://github.com/user-attachments/assets/df6c7ca0-725f-44ee-a26b-dadb81820a09)
jetzt dieses container image auf die Azure Container Registry pushen.
![image](https://github.com/user-attachments/assets/c22e5876-351e-4fb2-a9ad-bac902fbb689)
Dieser Schritt wird für jeden Container wiederholt. So sehen dann die gepushten container aus.
![image](https://github.com/user-attachments/assets/f70ab367-e30f-44be-9b02-2dad754834f5)
Container als web app deployen
![image](https://github.com/user-attachments/assets/0ec75047-8780-4bb0-9108-318937cff71c)
Einstellungen den App service plan
![image](https://github.com/user-attachments/assets/eb5e6bb3-880c-4fc7-a67e-e5cf085b92d4)
Resultat deploy to web app
![image](https://github.com/user-attachments/assets/a1d6dac2-f8cd-4eca-8bbf-c9db731246d1)
Einstellungen des web deployments
![image](https://github.com/user-attachments/assets/18ba4d26-bb89-4ec4-a40f-803aa65e13d2)
Seite die unter https://cavuotiabschlussnge.azurewebsites.net/ aufrufbar ist unter dem Network Tab kann die Verbindung zur gehostet Umgebung gesehen werden(Jetzt deaktiviert wegen kösten).
![image](https://github.com/user-attachments/assets/84cccb52-f2ad-4109-a70b-9e654fb2d9fe)
# CI/CD
main.yml erstellen, dass auf das erstellte container registry pushed wo neue images gebuildet werden um die Veränderungen zu aktualisieren.
![image](https://github.com/user-attachments/assets/d4025653-594a-4522-91c5-ca5090e472fc)
Secrects werden in den Settings des Githubs festgelegt
![image](https://github.com/user-attachments/assets/3a0015f6-4043-462e-b5f1-fb72232b0a85)
Secret für DOCKER_USERNAME und DOCKER_PASSWORD
![image](https://github.com/user-attachments/assets/c1aac2d2-a938-437c-8570-e8529560c353)

## Webseite wegen Kostengründen im moment nicht gehostet
**budget abgelaufen :(**